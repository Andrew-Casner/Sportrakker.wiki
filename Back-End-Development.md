[mongodb]: ./MongoDB
[express]: ./Express.js
[node]: ./Node.js
[npm]: ./Node-Packet-Manager
[restful]: https://en.wikipedia.org/wiki/Representational_state_transfer
[schema]: ./MongoDB#Schemas
[routes]: ./Express.js#creating-api-routes

# Back End Development  
## Tools
### MongoDB
[MongoDB][mongodb] is a NOSQL database that hold all of our information in documents.
### Node.js
[Node.js][node] is a back-end framework that allows us to set up our server and use all of the useful features of [npm][npm] to construct a powerful back-end. This links our server to our api routes to our database. 
### Express.js
[Express.js][express] is a back-end routing system that works with [Node.js][node] and allows us to read/write information in our database using a [RESTful][restful] design scheme. [Express.js][express] Also allows us to handle user login and permissions.
## Structure
The server folder holds all of the back-end data that runs the api routs, the database, and all other back-end needs.
+ server
  + [app](./../blob/develop/app/)
    + [models](./../blob/develop/app/models)
    + [routes](./../blob/develop/app/routes)
  + [config](./../blob/develop/config/)
  + [node_modules](./../blob/develop/node_modules/)
  + [package.json](./../blob/develop/package.json)
  + [server.js](./../blob/develop/server.js)


### app
The app folder holds most of the javascript code that runs the back-end.
#### models
The models folder holds all of the schema files for the database. [MongoDB][mongodb] uses sachemas to define the json object it will store in the database. Each model file should have the same name as the routes file it is associated to. Learn [how to create a new schema file here][schema].  
##### Current Schemas  
+ player.js  


#### routes
The routes folder holds all of the route files for the api. [Express.js][express] uses a [RESTful][restful] design scheme to define routes to allow communication to the database. Each schema needs to have a routes file with the same name. Each routes file needs to provide only the gets and sets that are required at the time. If you do not need to write to a specific variable in that schema there is no need to define a route that does this. If a route is needed then you can go in and create a route for your needs. Learn [how to create a new route file here][routes].
##### Current Routes
+ [player.js](./../blob/develop/app/routes/player.js)
  + /player
    + post
    + get
  + /player/:player_id
    + post
    + put
      + firstName
    + save


### config
The config folder contains all of the files necessary to build deploy are run the database.
### node_modules
The node_modules folder contains all of the npm packets. You will never have to edit this file.