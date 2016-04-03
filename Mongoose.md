# Mongoose ODM - Reference Guide

## Queries

### find()

```shell
# Call format
Model.find(id, [fields], [options], [callback]);

# EXAMPLES
# Find all: with deferred execution
var query = People.find();
query.exec(function(err, results) { ... } );

# Find all: execute immediately with callback
People.find(function(err, results) { .... } );

# Find: where 'firstName' === 'Steve'
People.find( { firstName : 'Steve' }, function (err, results) { ... } );

# Find: where 'firstName' === 'Steve'
#       only return fields 'firstName' & 'lastName'
People.find( { firstName : 'Steve' }, 'firstName lastName', function(err, results) { ... } );

# Find: where 'firstName' === 'Steve'
#       Do NOT include field 'middleName'
People.find( { firstName : 'Steve' }, '-middleName', function(err, results) { ... } );
```

### findOne()

```shell
# EXAMPLES
# find one: where 'firstName' === 'Steve'
People.findOne( { firstName : 'Steve' } );
```

### findById()

```shell
# find by ID
People.findById('132l423k413241234lndsafdslkjds', function(err, results) { ... } );
```

### Comparison Query Operators

```shell
# Comparison operators are identical to that within MongoDB
$gt:  greater than
$gte: greater than or equal to
$in:  exists in
$lt:  less than
$lte  less than or equal to
$ne:  not equal to
$nin: does not exist in

# Find all the people with age >= 18
People.find( { age: { $gte: 18 } }, function (err, results) { ... };
```

### where()

```shell
# Call format: Model.where(path, [val]) -- path: name of document field to query on

# Find all people with age >= 18 and < 30 & city === 'Toronto'
# NOTICE: does NOT use $ on comparators here, as it does if query provided in document form
People.where('age').gte(18).lt(30)
      .where('city').in('Toronto')
      .exec(function(err, result) { ... });
```