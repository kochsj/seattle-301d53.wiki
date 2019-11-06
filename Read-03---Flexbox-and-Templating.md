Handlebars.js is a JavaScript library and templating engine

Handlebars targets a script tag in your html

Script tags with the handlebars type.

Inside that script tag contains a literal “template” of what you would like to replicate in a JavaScript file.

Like:

```    
       <script id="entry-template" type="text/x-handlebars-template">
          <div class={{class}}>
              <h2>{{title}}</h2>
              <img src={{img}}>
              <p>{{description}}</p>
          </div>
       </script>
```

Inside the above script, you can see the template of what we would like handlebars to replicate

In this example, we have a <div> with a class of {{class}}

Inside of that <div class=“{{class}}”>, we have three things:
1. A <h2> tag with text content of {{title}}
2. An <img> tag with a source of {{img}}
3. A <p> tag with text content of {{description}}

Now that we have that template, we can make as many of those <div>’s as we would like!

First we need to target the script tag in our JavaScript file:
let source   = document.getElementById('entry-template').innerHTML;
“Source” is now the entire contents (i.e. innerHTML) of that script tase with ID=“entry-template”.

Now we need to use the Handlebars library to compile that html into a template useable by JavaScript:
let template = Handlebars.compile(source);
The compile method is invoked on the Handlebars object and takes in “source”. The innerHTML of our HTML template.
Now we can use (in this example) the variable ‘template’ as a constructor type function.

template(content) will construct the EXACT html that was provided in the script tag from earlier. 
It takes in an object. In this case ‘content’.
The object is exclusively key/value pairs.
The key’s are set by the HTML template.
The keys in our example:
1. {{class}}
2. {{title}}
3. {{img}}
4. {{description}}

However, these are key/value pairs.
We have the keys. Now we need the values.
The values are what we provide our JavaScript file to provide to the template.
THIS is what makes the templates a big deal. You can change just the values each time in the ‘content’ object, and return a completely new html element with the same shape. The same template.

Example:
Let content = {class: ‘image-holder’, title: ‘foo’, img: ‘./media/bar.png’, description: ‘foo bar’}
We assigned values to ALL the keys from the template.

template(content) = your completed html template ready to be appended into your document! 
