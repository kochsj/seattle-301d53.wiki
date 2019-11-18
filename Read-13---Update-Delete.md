Sending Data<br>
-When a form is submitted data is collected from the user and sent to a server using HTTP protocol<br>
--The form configures a http request to a server<br>
--The server returns a response based on the request<br>
--Two most important attributes of the form are the action and the method<br>

Action=(path to send the data)<br>
-inside of the form the path is determined as the location that the data is sent to<br>

Method=(how the data is sent)<br>
-from the action, the form knows where to send the request<br>
--the method determines how it is sent<br>
-GET and POST methods for html<br>
--get method asks for a server to return a static resource<br>
--post method asks server to take in some data and return the corresponding result<br>

HTTP request<br>
-Object containing header data and body data<br>
--header has metadata about browser<br>
--body has data telling the server what to do<br>
--a method is used to direct the server to do something with the body data<br>

Viewing HTTP requests<br>
-Chrome Dev Tools<br>
--select network<br>
--select all<br>
--select the route you want from the name tab<br>
--select headers<br>
-only URL is displayed to user<br>
--using GET<br>
--using POST will not display data in the URL bar<br>

Security<br>
-HTML forms are most commonly hacked<br>
-XSS (Cross site scripting)<br>
--injects harmful script into client's view<br>
--from a get request<br>
-CSRF (Cross site request forgery)<br>
--same idea as XSS but from a higher privilege user (admin)<br>
-SQL injection<br>
--attack on a database or a database query<br>
---can grab passwords, credit card numbers, secure things that are not intended to be shared<br>
-HTTP header injection<br>
--phishing attacks<br>
--happen when app create headers or emails<br>


