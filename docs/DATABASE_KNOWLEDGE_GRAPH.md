# Database Knowledge Graph — Enterprise Database Change Intelligence Platform

**Version:** 1.0.0-draft
**Date:** 2026-07-14
**Status:** Under Review

---

## 1. Purpose

The Database Knowledge Graph is a Neo4j 5 graph database that stores rich structural and semantic metadata about every object in the target SQL Server environment. It is the system's "understanding" of the database — used to map a human-readable change request to the specific tables, columns, keys, and dependencies that will be affected.

The knowledge graph is **read-only at query time**. It is populated and refreshed by a scheduled batch process that reads from the SQL Server system catalog using the `metadata-reader` identity.

---

## 2. Node Labels

| Label | Description |
|---|---|
| `Database` | The root SQL Server database being managed |
| `Schema` | A SQL Server schema (e.g., `dbo`, `hr`, `finance`) |
| `Table` | A user table |
| `Column` | A column within a table |
| `DataType` | A SQL Server data type (e.g., `nvarchar`, `decimal`) |
| `PrimaryKey` | A primary key constraint (may span multiple columns) |
| `ForeignKey` | A foreign key constraint |
| `UniqueConstraint` | A unique constraint |
| `Index` | A table index (clustered or non-clustered) |
| `View` | A SQL Server view |
| `StoredProcedure` | A stored procedure |
| `Function` | A scalar or table-valued function |
| `Trigger` | A DML trigger |
| `CheckConstraint` | A check constraint |
| `DefaultConstraint` | A column default constraint |

---

## 3. Node Properties

### `Table`

| Property | Type | Description |
|---|---|---|
| `id` | String | `{database}.{schema}.{table}` — unique identifier |
| `database` | String | Database name |
| `schema` | String | Schema name |
| `name` | String | Table name |
| `object_id` | Integer | SQL Server object_id |
| `row_count` | Integer | Approximate row count (from last refresh) |
| `created_at` | DateTime | Object creation date in SQL Server |
| `modified_at` | DateTime | Last DDL modification date |
| `has_row_level_security` | Boolean | Whether RLS is enabled |
| `is_temporal` | Boolean | Whether it is a system-versioned temporal table |
| `tags` | String[] | Custom semantic tags (e.g., `financial`, `pii`, `reference`) |
| `description` | String | Optional human-written description |
| `embedding` | Float[] | Vector embedding of table name + description (for semantic search) |
| `refreshed_at` | DateTime | Timestamp of last KG refresh for this node |

### `Column`

| Property | Type | Description |
|---|---|---|
| `id` | String | `{table_id}.{column_name}` |
| `name` | String | Column name |
| `ordinal_position` | Integer | Column order in the table |
| `is_nullable` | Boolean | Whether the column allows NULL |
| `is_identity` | Boolean | Whether it is an identity/auto-increment column |
| `is_computed` | Boolean | Whether it is a computed column |
| `max_length` | Integer | Max length in bytes (-1 for MAX) |
| `precision` | Integer | Numeric precision |
| `scale` | Integer | Numeric scale |
| `default_value` | String | Column default expression |
| `sensitivity` | String | `none`, `pii`, `financial`, `confidential` |
| `tags` | String[] | Custom tags |
| `description` | String | Optional human-written description |
| `embedding` | Float[] | Vector embedding for semantic search |

### `StoredProcedure` / `Function` / `View`

| Property | Type | Description |
|---|---|---|
| `id` | String | `{database}.{schema}.{name}` |
| `name` | String | Object name |
| `schema` | String | Schema name |
| `definition` | String | Source definition (masked of sensitive values) |
| `is_encrypted` | Boolean | Whether the definition is encrypted in SQL Server |
| `description` | String | Optional human-written description |
| `embedding` | Float[] | Vector embedding |

### `ForeignKey`

| Property | Type | Description |
|---|---|---|
| `id` | String | Unique FK identifier |
| `name` | String | Constraint name |
| `is_not_trusted` | Boolean | Whether the constraint is trusted |
| `delete_referential_action` | String | `NO_ACTION`, `CASCADE`, `SET_NULL`, `SET_DEFAULT` |
| `update_referential_action` | String | Same options |

---

## 4. Relationship Types

```
(:Database)-[:HAS_SCHEMA]->(:Schema)
(:Schema)-[:HAS_TABLE]->(:Table)
(:Schema)-[:HAS_VIEW]->(:View)
(:Schema)-[:HAS_PROCEDURE]->(:StoredProcedure)
(:Schema)-[:HAS_FUNCTION]->(:Function)

(:Table)-[:HAS_COLUMN]->(:Column)
(:Table)-[:HAS_INDEX]->(:Index)
(:Table)-[:HAS_PRIMARY_KEY]->(:PrimaryKey)
(:Table)-[:HAS_UNIQUE_CONSTRAINT]->(:UniqueConstraint)
(:Table)-[:HAS_CHECK_CONSTRAINT]->(:CheckConstraint)
(:Table)-[:HAS_TRIGGER]->(:Trigger)

(:Column)-[:IS_OF_TYPE]->(:DataType)
(:Column)-[:PART_OF_PRIMARY_KEY]->(:PrimaryKey)
(:Column)-[:PART_OF_INDEX]->(:Index)
(:Column)-[:PART_OF_UNIQUE_CONSTRAINT]->(:UniqueConstraint)

(:ForeignKey)-[:FROM_COLUMN]->(:Column)
(:ForeignKey)-[:TO_COLUMN]->(:Column)
(:Table)-[:HAS_FOREIGN_KEY]->(:ForeignKey)

(:View)-[:DEPENDS_ON]->(:Table)
(:View)-[:DEPENDS_ON]->(:View)
(:StoredProcedure)-[:DEPENDS_ON]->(:Table)
(:StoredProcedure)-[:DEPENDS_ON]->(:View)
(:StoredProcedure)-[:DEPENDS_ON]->(:StoredProcedure)
(:Function)-[:DEPENDS_ON]->(:Table)
(:Trigger)-[:TRIGGERS_ON]->(:Table)
(:Trigger)-[:DEPENDS_ON]->(:Table)
```

---

## 5. Indexes and Constraints

```cypher
-- Unique constraints (also create B-tree indexes)
CREATE CONSTRAINT table_id_unique FOR (t:Table) REQUIRE t.id IS UNIQUE;
CREATE CONSTRAINT column_id_unique FOR (c:Column) REQUIRE c.id IS UNIQUE;
CREATE CONSTRAINT schema_id_unique FOR (s:Schema) REQUIRE s.id IS UNIQUE;
CREATE CONSTRAINT database_id_unique FOR (d:Database) REQUIRE d.id IS UNIQUE;
CREATE CONSTRAINT procedure_id_unique FOR (p:StoredProcedure) REQUIRE p.id IS UNIQUE;

-- Full-text and range indexes for search
CREATE INDEX table_name_index FOR (t:Table) ON (t.name);
CREATE INDEX column_name_index FOR (c:Column) ON (c.name);
CREATE INDEX table_tags_index FOR (t:Table) ON (t.tags);
CREATE INDEX column_sensitivity_index FOR (c:Column) ON (c.sensitivity);

-- Vector index for semantic similarity search (Neo4j 5.13+)
CREATE VECTOR INDEX table_embedding_index FOR (t:Table) ON (t.embedding)
  OPTIONS {indexConfig: {`vector.dimensions`: 768, `vector.similarity_function`: 'cosine'}};

CREATE VECTOR INDEX column_embedding_index FOR (c:Column) ON (c.embedding)
  OPTIONS {indexConfig: {`vector.dimensions`: 768, `vector.similarity_function`: 'cosine'}};
```

---

## 6. Example Cypher Queries

### 6.1 Find tables matching a keyword

```cypher
MATCH (s:Schema)-[:HAS_TABLE]->(t:Table)
WHERE toLower(t.name) CONTAINS toLower($keyword)
   OR any(tag IN t.tags WHERE toLower(tag) CONTAINS toLower($keyword))
RETURN t.schema, t.name, t.description, t.row_count
ORDER BY t.name
LIMIT 20;
```

### 6.2 Find all columns for a table including type and sensitivity

```cypher
MATCH (t:Table {id: $table_id})-[:HAS_COLUMN]->(c:Column)-[:IS_OF_TYPE]->(dt:DataType)
RETURN c.name, c.ordinal_position, dt.name AS data_type,
       c.is_nullable, c.sensitivity, c.description
ORDER BY c.ordinal_position;
```

### 6.3 Find foreign key relationships for a table (both directions)

```cypher
MATCH (t:Table {id: $table_id})-[:HAS_FOREIGN_KEY]->(fk:ForeignKey)
MATCH (fk)-[:FROM_COLUMN]->(from_col:Column)
MATCH (fk)-[:TO_COLUMN]->(to_col:Column)<-[:HAS_COLUMN]-(to_table:Table)
RETURN fk.name, from_col.name AS local_column,
       to_table.name AS referenced_table, to_col.name AS referenced_column,
       fk.delete_referential_action
ORDER BY fk.name;
```

### 6.4 Find all objects that depend on a table (impact analysis)

```cypher
MATCH (t:Table {id: $table_id})<-[:DEPENDS_ON*1..3]-(dependent)
RETURN labels(dependent)[0] AS object_type,
       dependent.schema, dependent.name
ORDER BY object_type, dependent.name;
```

### 6.5 Semantic vector search for relevant tables

```cypher
WITH $query_embedding AS queryEmbedding
CALL db.index.vector.queryNodes('table_embedding_index', 10, queryEmbedding)
YIELD node AS t, score
WHERE score > 0.75
RETURN t.schema, t.name, t.description, score
ORDER BY score DESC;
```

### 6.6 Find all financial-tagged columns across all tables

```cypher
MATCH (t:Table)-[:HAS_COLUMN]->(c:Column)
WHERE c.sensitivity = 'financial'
RETURN t.schema, t.name AS table_name, c.name AS column_name,
       c.description
ORDER BY t.name, c.name;
```

---

## 7. Refresh Process

The knowledge graph is refreshed by the `sql-gateway` metadata reader on a configurable schedule (default: every 6 hours).

### Refresh Strategy

1. **Incremental refresh** (default): The refresh process compares `modified_at` timestamps from SQL Server system catalogs against the `refreshed_at` timestamps on graph nodes. Only changed objects are updated.
2. **Full refresh** (manual trigger): Drops and recreates all nodes and relationships. Used after significant schema changes.

### Refresh Steps

```
1. SQL Gateway (metadata-reader identity) queries sys.tables, sys.columns, etc.
2. For each object:
   a. Upsert node properties in Neo4j
   b. Generate text embedding from name + description + tags
   c. Store embedding on node (vector index updated automatically)
3. Rebuild all relationships (FK, dependency, etc.)
4. Update `refreshed_at` timestamp on each node
5. Write refresh summary to PostgreSQL (table: workflow.kg_refresh_log)
```

### Embedding Generation

Text embeddings are generated by the AI Orchestrator using a lightweight, locally-runnable embedding model (e.g., `text-embedding-004` via the Gemini Embeddings API or a local `sentence-transformers` model). The model is configurable. Embeddings are stored at 768 dimensions by default.

---

## 8. Knowledge Graph Tagging Schema

Custom tags on `Table` and `Column` nodes power business-rule routing:

| Tag | Applied To | Effect |
|---|---|---|
| `financial` | Column | Triggers financial invariant check before execution |
| `pii` | Column | Column values masked in AI prompts and logs |
| `confidential` | Column | Column values masked; access logged with extra detail |
| `reference` | Table | Identifies lookup / reference data tables |
| `audit-target` | Table | Post-execution audit reads performed automatically |
| `high-volume` | Table | Row-count expectations tightened; extra confirmation required |
| `system` | Table | Table used by SQL Server internals; writes blocked |

Tags are maintained in the knowledge graph and can be added or updated by a DBA or system administrator via the desktop web application's metadata browser.
