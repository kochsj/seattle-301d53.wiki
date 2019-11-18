Call Stack<br>
-An "order of operations" for an interpreter<br>
--like a JavaScript interpreter in your browser<br>
-Like a stack of lunch trays<br>
--when a function is called it is added to the top of the call stack<br>
---interpreter starts running the function<br>
--functions that call other functions are added on top of that original function on the stack. "On-top"<br>
--functions come off the stack as they are completed (LIFO)<br>
---Last In First Out

Synchronicity<br>
-The call stack is alone<br>
--single threaded. can do one process at a time.<br>
--functions are added on top and called in order "top" to bottom<br>
--this makes the call stack "synchronous"<br>
-Functions called outside of the call stack are "asynchronous" functions<br>

