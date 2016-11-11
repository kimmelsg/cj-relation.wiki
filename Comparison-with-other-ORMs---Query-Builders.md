This is a WIP, may not be perfect.

###Connecting to a database with Relation:

Define these env variables: 

```
DB_DRIVER, DB_HOST=127.0.0.1, DB_USERNAME, DB_PASSWORD, DB_NAME
```

Now you can `import { Model } from 'relation'` and you are all connected.


###With Knex

Make a new file that imports knex and sets it up. You must use this instance anywhere you want to make queries.

```js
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

```js
var Sequelize = require('sequelize');

var sequelize = new Sequelize('database', 'username')
```

As you can see, these libraries require you to learn their way of connecting and then you must pass around that instance. With relation, you set env variables like you may be used to from frameworks such as rails, laravel, etc.


###Lazy Loading Relationships With Relation

```js

import { Model } from 'relation'


export default class User extends Model {
  chats() {
    return this.hasMany(Chat)
  }
}

export default class Chat extends Model {

}

let user = await User.first()

//has many results return a query builder instance
let chats = await user.chats.first()

```

###Sequelize

You can only eager load a relationship. There is no lazy loading that I am aware of.

```js
var User = this.sequelize.define('user', {/* attributes */})
  , Chat  = this.sequelize.define('chat', {/* attributes */});

User.hasMany(Chat);

User.first({
  include: [
    {model: Chat, as: 'Chats' }
  ]
})
```


###Query Building With Relation

```js
import { Model } from 'relation'

export default class Chat extends Model {

}

async function() {
  await Chat.select('name').get()
}
```

###With Knex

```js
var knex = require('knex')({
  client: 'mysql',
  connection: {
    host : '127.0.0.1',
    user : 'your_database_user',
    password : 'your_database_password',
    database : 'myapp_test'
  }
});

async function() {
  await knex('chats').select('name')
}
```