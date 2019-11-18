EJS Getting Started<br>
-add node modules<br>
--npm init -y<br>
--nmp install -S body-parser cors ejs<br>
-write out basic server.js file<br>
--const express = require('express');<br>
--const bodyParser = require('body-parser');<br>
--const cors = require('cors');<br>
--const path = require('path');<br>
--const app = express();<br>
--app.use(bodyParser());<br>
--app.use(cors());<br>
--app.set('views', path.join(__dirname, 'views');<br>
---for the view of ejs (or any engine)<br>
----concatenate the current working directory and a folder called 'views'<br>
--app.set('view engine', 'ejs');<br>
--app.get('/', function(req,res){res.render('index');});<br>
---the res.render looks inside of 'views' directory for file 'index'<br>
--app.listen(3000, function(){console.log('listening on 3000');});<br>
-create a dir called views<br>
--add an index.ejs<br>
--add some basic html "hello world"<br>
-test it out!<br>


Injecting a variable<br>
-response.render takes three params<br>
--view (string of file name/path)<br>
--object of local variables<br>
--callback function<br>
-Inject a variable by adding an object to render params<br>
--{foo: 'bar'}<br>
-Add ejs tags <%= foo %> to index.ejs<br>
-- <%= the equal means that ejs is going to evaluate a variable for you<br>

Iterate over an array of values<br>
-Value of render param object is an array<br>
--{people: [{name: 'john'}, {name: 'brian'}, {name: 'lena'}]}<br>
-add ejs tags to html with a for loop<br>
-- <% for(let person of people) { %><br>
-- <li person.name /li><br>
-- <% } %> (closes off for loop)<br>
-Test it out!<br>
--adds three <li's (john, brian, and lena)<br>

If/Else Statements<br>
-Useable inside ejs tags<br>
-- <% if(person.name === 'brian') { %><br>
-- <li Principal Instructor: <%= person.name %>/li><br>
-- <% else { %><br>
-- <li Instructor: <%= person.name %> /li><br>
-- <% } %><br>





