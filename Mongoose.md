# Mongoose ODM - Reference Guide

## Queries

### find()

```shell
Call format: Model.find(id, [fields], [options], [callback]);

EXAMPLES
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
EXAMPLES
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
Call format: Model.where(path, [val]) -- path: name of document field to query on

# Find all people with age >= 18 and < 30 & city === 'Toronto'
# NOTICE: does NOT use $ on comparators here, as it does if query provided in document form
People.where('age').gte(18).lt(30)
      .where('city').in('Toronto')
      .exec(function(err, result) { ... });
```


## Updating/Remove Documents

### update()

```shell
Call format: Model.update(conditions, update, [options], [callback]);

# Update hair color of everyone with 'firstName' === 'Steven' to 'blonde'
People.update( { firstName: 'Steven' }, { hairColor: 'blonde' },
               function(err, numAffected, rawResponse) { ... } );
```

update() OPTIONS:

```shell
safe [=true]: safe mode -- default to value set in schema
upsert [=false]: create document if it does not match
multi [=false]: determines if multiple documents should be updated
strict: override the strict option for this update
overwrite [=false]: disables the update-only mode to allow for overwrite of document
```

### remove()

```shell
Call format: Model.remove(conditions, [callback])

# Remove all entries created on Oct 31 2015
var removeDate = new Date(2015, 10, 31);
People.remove( { createdOn: removeDate }, function(err) { ... } );
```

### findByIdAndUpdate()

```shell
Call format: Model.findByIdAndUpdate(id, update, [options], [callback]);

# OPTIONS
new [=true]: return modified document instead of original
upsert [=false]: create document if does not match
select: specify the document fields to return
```

### findByIdAndRemove()

```shell
Call format: Model.findByIdAndRemove(id, [options], [callback]);

# OPTIONS
select: specify the document fields to return in raw mongoDB results
```

### Query Helpers: sort(), limit()

```shell
# sort(), limit()
People.find()
      .sort( { firstName: 'desc' } )
      .limit(10)
      .exec(function(err, results) { ... });
```