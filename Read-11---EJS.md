EJS Getting Started<br>
-add node modules
--npm init -y
--nmp install -S body-parser cors ejs
-write out basic server.js file
--const express = require('express');
--const bodyParser = require('body-parser');
--const cors = require('cors');
--const path = require('path');
--const app = express();
--app.use(bodyParser());
--app.use(cors());
--app.set('views', path.join(__dirname, 'views');
---for the view of ejs (or any engine)
----concatenate the current working directory and a folder called 'views'
--app.set('view engine', 'ejs');
--app.get('/', function(req,res){res.render('index');});
---the res.render looks inside of 'views' directory for file 'index'
--app.listen(3000, function(){console.log('listening on 3000');});
-create a dir called views
--add an index.ejs
--add some basic html "hello world"
-test it out!


Injecting a variable<br>
-response.render takes three params
--view (string of file name/path)
--object of local variables
--callback function
-Inject a variable by adding an object to render params
--{foo: 'bar'}
-Add ejs tags <%= foo %> to index.ejs
-- <%= the equal means that ejs is going to evaluate a variable for you

Iterate over an array of values<br>
-Value of render param object is an array<br>
--{people: [{name: 'john'}, {name: 'brian'}, {name: 'lena'}]}<br>
-add ejs tags to html with a for loop<br>
-- <% for(let person of people) { %><br>
-- <li> person.name</li><br>
-- <% } %> (closes off for loop)<br>
-Test it out!<br>
--adds three <li> (john, brian, and lena)<br>

If/Else Statements<br>
-Useable inside ejs tags<br>
-- <% if(person.name === 'brian') { %><br>
-- <li>Principal Instructor: <%= person.name %></li><br>
-- <% else { %><br>
-- <li>Instructor: <%= person.name %> </li><br>
-- <% } %><br>





