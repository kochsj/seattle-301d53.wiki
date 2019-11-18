Functional Programing <br>
--A Style of Programing that ensures that data can be worked with but is protected/preserved

Pure functions <br>
--Functions that do not have any side-effects<br>
-do not alter other variables or objects<br>
-can return the same result given the same parameters; over and over.<br>
-does not use global variables inside function<br>
-does not include random numbers<br>

Immutability<br>
--Immutable data is data that can not be altered<br>
---functional programing protects data, and writes functions that preserve immutability<br>

Functions are treated as "First-Class entities"<br>
--functions are treated like values and can be passed around like data<br>
---a function can be passed a parameter that IS a function<br>
---using a function inside of a function preserves immutability AND returns the same result every time given the same parameters<br>

Higher-Order Functions<br>
--a function that takes one or more functions as arguments<br>
--OR a function that returns a function as a result<br>
---filter, map, and reduce are examples<br>
----can take in a function to return a result<br>

Refactoring code<br>
--Refactoring JavaScript increases performance and readability<br>
---also reduces mutability, therefore increasing app stability<br>
--refactoring code a lot of the time means creating helper functions<br>
---single responsibility rule<br>
---you can then pass helper functions as parameters into the higher-order function