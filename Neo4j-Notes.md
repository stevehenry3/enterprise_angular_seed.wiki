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

Neo4j uses its own custom query language called `Cypher`.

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
# 'UNION': join 2 result sets 
# -- this requires the field name joined on is the same in both sets
# -- UNION removes duplicates. To avoid this, use 'UNION ALL'
MATCH (a:Person) RETURN a.name AS NameOrTitle UNION MATCH (b:Movie) RETURN b.title AS NameOrTitle

# 'WITH': manipulate result set
# -- ex. return only Persons WHERE more than 3 people share the same name
MATCH (a:Person) WITH a.name AS name, count(a) AS count ORDER BY name WHERE count > 3 RETURN name

# 'WHERE' predicates: ALL, ANY, NONE, SINGLE, EXISTS
# -- ex. find all Persons who have directed a movie
MATCH (a:Person) WHERE EXISTS((a)-[:DIRECTED]->(:Movie)) return a.name

# SCALAR functions: LENGTH, TYPE, ID, COALESCE, HEAD, LAST, TIMESTAMP, TOINT, TOFLOAT, TOSTRING

# Collection functions: NODES, RELATIONSHIPS, LABELS, EXTRACT, FILTER, TAIL, RANGE, REDUCE

# Math: ABS, ACOS, ASIN, ATAN, COS, COT, DEGREES, EXP, FLOOR, ROUND, SQRT

# String: STR, REPLACE, SUBSTRING, LEFT, RIGHT, LTRIM, RTRIM, TRIM, LOWER, UPPER, SPLIT

```