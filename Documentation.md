## Introduction
The project "ProfsPlanenProjekte" is a small web 2.0 application that aims to digitally support the planning process for the project assignments each semester.
This document briefly describes the structure and technical concept of the application.
## Backend
The backend is written purely in NodeJS and all within the file `app.js`.
HTTP is used for communication with the frontend. The HTTP server uses the NodeJS package [Express](https://expressjs.com). To start the HTTP server it is first imported and initialized via 
```
var express = require('express');
var app = express();
```
The webserver then gets configured to accept JSON request bodies by using another NodeJS package called `Body-Parser`
```
app.use(bodyParser.json());
```
The individual API endpoints for data exchange are declared with their HTTP verb (get, put, delete, ...), a path and an anonymous function for handling the request and producing the response. 
```
app.<verb>('<PATH>', function (req, res) {
  <HANDLER CODE>
});
```
To communicate with the MariaDB database in which all the project data is saved, the NodeJS package `mariadb` is used. The queries are sent through a connection pool which is initiated once at launch.
```
const pool = mariadb.createPool({
  host: '127.0.0.1',
  user: 'root',
  password: 'root',
  database: 'profs_planen_projekte',
  connectionLimit: 5
});
```
A connection can be requested from the pool with the function `getConnection()` and used to send a query to the database using the `query(<QUERY_STRING>)` function.

## Frontend
The frontend is written with the JavaScript-based library [Vue.js](https://vuejs.org/). For the development of this application, a variant `Vue-CLI` was chosen that features command-line operations to create and maintain the application e.g creating new Vue pages. The design is material-based and uses a CSS library called `VueMaterial` for predefined component styles.

To communicate with the backend the [Vue AXIOS ](https://vuejs.org/v2/cookbook/using-axios-to-consume-apis.html) API is used.

UI unit tests are conducted with the testing suite [Jest](https://github.com/vuejs/vue-test-utils-jest-example). With it, single Vue components can be tested with input data using state validation of the DOM elements.

## Future
To further improve the application more unit tests as well as integration testing should be added to both front- and back-end. Furthermore, an account system with individual roles/permissions could be added to separate admins, professors, and students.