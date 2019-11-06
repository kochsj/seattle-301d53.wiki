removing .require() today
--it is static. it is not modular

client to server -> server to other server (API) -> back to the server ->back to client
app.get('/', (req, res) => {

//route definitions
app.get('/location', locationHandler);
app.get('/weather', weatherHandler);
app.use('*', notFoundHandler);
app.use(

"Promise:"
do some work....
idc when you finish, but when you do, return the data OR error
similar to .get(target, callbackfunction) except...

"Call Stack" JS and NODE both use v8 engine to run the code
like a lunchtray - LIFO last in first off (pop off the stack)
JavaScript pulls down the first line on a "stack"
if it can run it 'pops' it off of the stack
if it can not run then it stacks higher
promises and callback's are asynchronous and are not put on the call stack. They are run parellel to the call stack

instead using implicit return
let longTask = (status) => new Promise; 

SEE REPL.IT: https://repl.it/@StephenKoch/class-07-301

strings in package.json
"start": "node server.js"

control c restarts the server in terminal

Headers are like an envelope. With a return address and a TO: address. like to Google.com give me cats.

console.developers.google.com
--Add project
--new project
--name it. it will create an API key.
--enable API and services
--search for Map (maps javascript api) enables that API
--maps static api (draws map on the screen)
--search geo (geocoding api) gets lat/lng
--go to credentials
--create an api key
--paste into .env file

decodeURIComponent('gibberish url')
--makes your query (after "?") readable