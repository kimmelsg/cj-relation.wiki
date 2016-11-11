###Connecting to a database with Relation:

Define these env variables: 

```
DB_DRIVER, DB_HOST=127.0.0.1, DB_USERNAME, DB_PASSWORD, DB_NAME
```

Now you can `import { Model } from 'relation'` and you are all connected.


###With Knex:

Make a new file that imports knex and sets it up. You must use this instance anywhere you want to make queries.

```
var knex = require('knex')({
  client: 'mysql',
  connection: {
    host : '127.0.0.1',
    user : 'your_database_user',
    password : 'your_database_password',
    database : 'myapp_test'
  }
});
```

###Sequelize

```
var Sequelize = require('sequelize');

var sequelize = new Sequelize('database', 'username')
```

As you can see, these libraries require you to learn their way of connecting and then you must pass around that instance. With relation, you set env variables like you may be used to from frameworks such as rails, laravel, etc.


###Query Building

talk about promise for eager loads 