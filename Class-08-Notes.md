SQL queries retrieve data 

CRUD operations
Create
Read
Update
Destroy


Create
//creates a table named 'example'
--CREATE TABLE example(
//schema -- sets coulmn definitions 
  column1 INTEGER PRIMARY KEY,
//this schema sets as an integer
  column2 VARCHAR(50),
//sets as a variable character with max lengths of 50 characters
  column3 DATE NOT NULL
//sets as a date (required)
alter
--INSERT INTO (adds things)
drop
truncate

data types
--integer
--float
--char
--varchar

models (like constructor in JavaScript) a blueprint of how data should be created
  CREATE TABLE employees(
  --id INTEGER PRIMARY KEY
  --name VARCHAR(50)
  --age INTEGER
  --billingRate INTEGER
  --hours INTEGER
);

READ - QUERING DATA
--use SELECT
with optional constraints to build rich queries
--FROM, WHERE, BETWEEN, AND, ORDER BY, DESC
the query returns an object.. key/values

UPDATE - UPDATING DATA
--use UPDATE
always use a condition 
UPDATE articles
SET author
WHERE author

DELETE -- DELETE DATA
--use DELETE FROM 

demo SQL file is being sent up to class repo
psql -d demodb -f schema.pg
ps load into database: demodb, this file: schema

on a request there is a query object. the key/value pairs in the query are attached as parameters in the query object

client.query to be able to go to your database and use ANY C.R.U.D methods
has optional parameter. that make the values dynamic