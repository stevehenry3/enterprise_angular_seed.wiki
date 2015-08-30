# Installation & Setup

### Download

Download from [MongoDB Downloads](https://www.mongodb.org/downloads).

# Running MongoDB

### Start MongoDB Server

Before the server can run, a folder must be made to store the database information.

```sh
# Navigate to the folder where the binaries are stored (ex. `mongod`, `mongo`)
# Create folder for database files
mkdir db
# Start server
./mongod --dbpath db
```

### Start Mongo Console

This can be used to run commands against the currently running database.

```sh
./mongo
```

# Mongo Commands

These can be run from the Mongo console.

```sh
# Create/switch to a database
use <database_name>
# List collections in a database
show collections

# Show all documents in a collection
db.<collection_name>.find()

# Insert document into collection
db.<collection_name>.insert( { <document> } );

