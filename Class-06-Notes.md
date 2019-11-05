WRRC - Web request response cycle
--req and res
--client and server

client -->req---> server -->res--->client

This process is stateless. There is no record of the request or response. No previous knowledge of reqs and res. Unless we build in knowledge (like cookies)

All of this falls under another bubble called R.E.S.T (rest methods and actions) Representational State Transfer
Like .get() [get data from a database] or .post() [sending data to a database] or .put() [updating data in a database] .delete() [delete from database]

three parts of your request [OBJECT]
1) method - (verb) do we want to add? delete? get? etc..
2) Headers - information that you are sending with (like an authentication)
3) Body - usually for post/put request (if I want to add something.. then i need something to add[body]) 
ex. request.body.class = "301"

three parts of a response [OBJECT]
1) status code (ex. send back a '200' for a good get request. '404' for a bad request.)
2) header (information that is being sent with)
3) body (the data)

API = application programing interface

How to write async code: ajax and express. More how to know when to make an async request.

Express is the connective tissue to make api's. express.get express.put etc.... We didn't have to create prototype methods to .get .push etc....

npm: node package manager

npm i (install)
npm i -g (global)
npm we use to install things (dependencies) in each of our projects. NOT globally.
npm init (series of questions to link your server)
npm init -y (yes to all)


1st thing you do when you are making an app
1) touch server.js
2)npm init -y (makes a package.json)

package.json is crucial to node. it tells you the dependencies that your app needs. Name and version are required.

npm install --save express is old way 
npm i express (installs express in your directory)

everything you install via npm will be stored in node_modules in the directory.

npm i cors (cross origin resource sharing - allows us to make requests to our api and set access limits)

npm i dotenv (environment variable management tool - can target project specific environment variables instead of global environment variables like keys in a terminal)

package-lock.json is a version control. If a version changes in your packages and it crashes your app, this is a fall back for the app. Brian and John delete it.

npm i (by itself)(looks inside the directory’s package.json file and installs ALL the dependencies)

**Building out a server**
(Should be able to listen to a port by muscle memory by the end of 301)
'use strict';

//PULLING IN 3 third party packages
require('dotenv').config();
const express = require('express');
//require is an app called require.js that pulls all of the apps/files from node_modules into your .js file.
const cors = require('cors');

//APPLICATION CONSTANT --- brings in the express object for use
const app = express();
const PORT = process.env.PORT || 3000; //most people recognize 3000 as a backend port number

app.listen(PORT, () => {
  console.log(`Listening on PORT ${PORT}');
});


RUN THE APP
node server.js
node <JS filename> (runs any js file)

inside the package.json file there are "scripts" (we can create more later)
use: npm run <script name> (start will run the js file)

dotenv holds the environment variables. it can set the PORT from "process.env.PORT"
touch .env
open .env in VSCode
type: PORT=3001

express gives us route methods for use to use. actual functions. not the rest methods (get, pull, put delete)
ex: app.get('/cool', (request/response) => {
  response.send('cool data from the /cool route');
});

http://localhost (easiest way to grab your own IP address) . <portname> /request name
http://localhost.3001/cool
sends 'cool data from the /cool route'

//other ways to check response from your server
install postman, click on plus button, select type of method, 
[httpie is a way to get headers back in the terminal. installed via npm]


Looking at shape of json data...
1) array of objects
2) point to locations of those arrays
3) 

app.get('/location', (req, res) => {
  // send the users current location back to them
  const geoData = require('./data/geo.json');
  const city = request.query.data;
  const locationData = new Location(city, geoData);
  response.send(locationData);
});

function Location(city, geoData){
  this.search_query = city;
  this.formatted_query = geoData.results[0].formatted_address;
  this.latitude = geoData.results[0].geometry.location.lat;
  this.longitude = geoData.results[0].geometry.location.lng;
}