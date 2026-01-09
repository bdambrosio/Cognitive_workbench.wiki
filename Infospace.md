# Infospace Memory (Notes & Collections)

Infospace implements a layered memory model for LLM cognitive agents, providing structured storage and retrieval of information.

## Core Concepts

### Notes
Pieces of text with metadata. All Notes are:
- Indexed (embedded) for semantic search
- Stored persistently in `scenarios/<world_name>/resources/`
- Identified by unique IDs (e.g., `Note_123`)

### Collections
Sets of Notes (or other Collections). Collections support:
- Set-theoretic operations (union, intersection, difference)
- Indexing for semantic search within the collection
- Named collections (e.g., `"minecraft"` collection for documentation)

## Layer 1: Structural Operations

Base primitives operate on Notes and Collections as structural entities (not content-aware):

**Note Operations:**
- `create-note`: Create a new Note with text content
- `load`: Retrieve a Note by ID

**Collection Operations:**
- `create-collection`: Create an empty Collection
- `add`: Add Note or Collection to a Collection
- `remove`: Remove Note from Collection
- `union`: Combine two Collections
- `set-difference`: Remove items from one Collection that exist in another
- `intersection`: Find common items between two Collections
- `is-empty`: Check if Collection is empty
- `size`: Get number of items in Collection

## Layer 2: Content-Aware Operations (Text)

Operations that work with Note content as raw text:

**Indexing:**
- `index`: Index a Collection for semantic search (required before searching within it)
- Large Notes are automatically segmented and indexed by segment

**Search Primitives:**
- `search-notes`: Global discovery across all Notes (no target needed)
- `search-collections`: Global discovery across all Collections (no target needed)
- `search-within-collection`: Search within a specific indexed Collection (requires target)

All search primitives return structured Notes with:
- `text`: First paragraph preview (200 chars max)
- `metadata.source_id`: Original Note/Collection ID
- `metadata.uri`: URI field (Note/Collection ID or extracted URI)
- `metadata.score`: Search relevance score (0.0-1.0)
- `metadata.type`: "Note" or "Collection"

## Layer 3: Structured Content Operations (JSON)

Operations that assume Notes contain JSON/dict content:

**SQL-like Operations:**
- `project`: Extract specific fields (SELECT columns) → new Collection with subset of fields
- `pluck`: Extract single field as simple values → Collection of values
- `filter-structured`: Filter by field conditions (WHERE clauses) → filtered Collection
- `sort`: Sort by field value (ORDER BY) → sorted Collection
- `join`: Combine two Collections on matching field (INNER JOIN) → merged Collection

## Plan-Local Bindings

During plan execution, variables (`$var_name`) are bound to resource IDs via `plan_bindings`:
- Variables are plan-local (cleared after plan completes)
- Resources (Notes/Collections) persist across plans
- Pattern: `plan_bindings['$var_name'] = 'Note_123'` or `'Collection_456'`

## Persistence

- Resources stored in `scenarios/<world_name>/resources/resources.json`
- Vector indexes stored in `scenarios/<world_name>/resources/*.faiss` and `*.meta`
- Resources loaded on executor initialization
- Auto-saved on resource mutations

## Usage Patterns

**Discovery:**
```
search-notes → Collection of matching Notes
load → Note content
```

**Structured Query:**
```
search-collections → Collection of Notes
filter-structured → Filtered Collection
project → Extract fields
sort → Ranked results
```

**Collection Building:**
```
create-collection → Empty Collection
add → Add Notes to Collection
index → Enable semantic search within Collection
search-within-collection → Find items in Collection
```
