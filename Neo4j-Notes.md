# Install Neo4j

```
# Mac
brew install neo4j
```

# Start Neo4j Server

```
# Start
neo4j start
# View in browser
http://localhost:7474
```

For the database location, click the "graph dots" (top-left in side-bar) -> Database -> Location.

# Queries

Example 1: Query

```
# NOTE: The order of 'RETURN', 'ORDER BY', and 'LIMIT' must be in order provided
MATCH (a:Person)-[:`ACTED_IN`]->(b) RETURN a,b ORDER BY b.title LIMIT 25
```

Example 2: Query with Filter

```
# Using 'WHERE' clause
MATCH (a:Person)-[:`ACTED_IN`]->(b) WHERE a.name='Keanu Reeves' RETURN a,b ORDER BY b.title LIMIT 25

# Using inline syntax
MATCH (a:Person{name: 'Keanu Reeves'})-[:`ACTED_IN`]->(b) RETURN a,b ORDER BY b.title LIMIT 25
```

Example 3: Other keywords

```
# 'SKIP': skip the first X results
MATCH (a:Person{name: 'Keanu Reeves'})-[:`ACTED_IN`]->(b) RETURN a,b ORDER BY b.title SKIP 2

# 'AS': rename field title
# 'UNION': join 2 result sets (this requires the field name joined on is the same in both sets)
MATCH (a:Person) RETURN a.name as NameOrTitle UNION MATCH (b:Movie) RETURN b.title as NameOrTitle
 
```