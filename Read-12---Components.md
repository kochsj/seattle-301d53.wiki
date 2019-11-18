EJS Partials<br>
-Partials are templates of html<br>
--modularize things like a header and footer<br>
---things that you want to reuse over and over across many views<br>
--Partials can be used in any number of other html pages<br>

Including EJS Partials<br>
-Use <%- include(partial/file/name) %><br>
--Type this into your .ejs page's html where you want the partial to be included<br>
--make sure to use <%-<br>
---the "-" allows the template to return the "unescaped" html (ex. includes "<" etc)<br>
