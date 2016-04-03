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
#       do NOT include
People.find( { firstName : 'Steve' }, 'firstName lastName -middleName', function(err, results) { ... } );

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


