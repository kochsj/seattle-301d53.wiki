Database Normalization<br>
-process used to normalize db<br>
-tables and columns<br>
-column is specific topic<br>
--by limiting a table to one purpose<br>
--eliminate repeat data in your DB<br>

Reasons for db normalization<br>
-3 main reasons<br>
-1)minimize duplicate data<br>
--increases storage<br>
--decreases performance<br>
--harder to maintain<br>
---if an address for a location changes, you need to change 100s of locations<br>
----instead of one<br>
2)minimize or avoid modification issues<br>
-three modification anomalies<br>
--insert anomalies<br>
---need to know a primary id<br>
--update anomalies<br>
---if office changes multiple rows need to be changed (like in address example)<br>
--delete anomanomalies<br>
---deletion of a row deletes more than one set of facts<br>
3)simplify queries<br>
-w/o normalization there are search issues<br>
--if you want to find all the rows with a key value you need to write a long query<br>
--you would need many union queries to make one new table result<br>

Three rules of db normalization<br>
-they depend on each-other<br>
-forms are progressive<br>
-to get a 3rd nf you need to adhere to first form and 2nd form<br>
-1st 2nd and 3rd normal form<br>
--1nf
---information is stored in relational table
---atomic values
---no repeating groups of columns
--2nf
---inside the first normal form and all columns depend on the primary key
--3nf
---inside 2nf and all columns are not transitively dependent on the primary key

