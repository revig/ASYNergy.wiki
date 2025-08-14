[The Controller](#the-controller)  

[The View](#the-view)  

[Using an Event Modifier](#using-an-event-modifier)  

[Call a LiveCode Function to Modify the User Input](#call-a-liveCode-function-to-modify-the-user-input)  

[Fire the Event from Global JavaScript](#fire-the-event-from-global-javascript)  

---


This example shows how to use an event modifier and how to call LiveCode functions to modify input data.  

## The Controller

Let's start with the controller, in this case called `asynBinding.lc`.    

```
<?lc

put "asynBinding,index,name" into gControllerHandlers


command asynBinding
  rigLoaderLoadLibrary "ASYNergy"
end asynBinding


command index
  get rigLoadView("asynBindingView")
end index


command name
  rigAsynRespond "{{name}}"
end name
```

As we are dealing with ASYNergy, we need to load the ASYNergy library calling `rigLoaderLoadLibrary "ASYNergy"`.  
There is one additional handler `name` that sends the value of a "model" with attribute value "name" as a response to the client.  

## The View
  
Here is the corresponding view; it's name is `asynBindingView.lc`.  

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
  </head>

  <body>

    <div style="float: left;margin-right: 20px;">

      <input asyn:model="name" type="text">

    </div>
        
    <div>
      <p style="float: left;margin: 0;">Hello &nbsp;</p>
      
      <div asyn:mutable="name"></div>
    </div>

    [[gData["asynergyScript"] ]]
  </body>
</html>
```

There is one input field with an `asyn:model` directive, and there is the corresponding element with an `asyn:mutable` directive. Please note that the attribute values are identical. Furthermore, there is a `gData` variable `[[gData["asynergyScript"] ]]` that inserts the ASYNergy JavaScript code.  
  
Now visit your site using a URL similar to this: `mySite.com/index.lc/asynBinding` or use `mySite.com/asynBinding`, provided that you removed `index.lc` by using a `.htaccess` file.  
Type something like "Jane" in the input field. You'll notice that with every keystroke, the content of the "mutable" (div) element is updated and synchronized with the input field.  
  
## Using an Event Modifier
  
Let's say we want the "mutable" element's contents only to be synchronized when the user hits `Enter` in the input field. So, we replace the `asyn:model` directive with an `asyn:keydown` directive and add an `.enter` modifier like `asyn:keydown.enter="name"`.  

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
  </head>

  <body>

    <div style="float: left;margin-right: 20px;">

      <input asyn:keydown.enter="name" type="text">

    </div>
        
    <div>
      <p style="float: left;margin: 0;">Hello &nbsp;</p>
      
      <div asyn:mutable="name"></div>
    </div>

    [[gData["asynergyScript"] ]]
  </body>
</html>
```

Now when you type something in the input field, nothing happens. Only when you press the `Enter` key does the content of the "mutable" element get updated.  
  
## Call a LiveCode Function to Modify the User Input
  
Suppose you want to format the content of the "mutable" element. This can be easily achieved just by adding the appropriate LiveCode function name to the value of the  `asyn:mutable` directive like `asyn:mutable="name.mergMarkdownToXHTML"`.  

Note: This assumes that you have installed the mergMarkdown external.  
  
```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
  </head>

  <body>

    <div style="float: left;margin-right: 20px;">

      <input asyn:keydown.enter="name" type="text">

    </div>
        
    <div>
      <p style="float: left;margin: 0;">Hello &nbsp;</p>
      
      <div asyn:mutable="name.mergMarkdownToXHTML"></div>
    </div>

    [[gData["asynergyScript"] ]]
  </body>
</html>
```

Type something like "\*Jane\* \*\*Doe\*\*" in the input field and hit `Enter`. The HTML of the "mutable" div element is now:  

```html
<p>
	<em>Jane</em>

	<strong>Doe</strong>
</p>
```

and you see:  

Hello *Jane* **Doe**  
  
The revIgniter ASYNergy library currently supports 112 LiveCode functions that can be applied. You can find the list of these function names in the revIgniter library ASYNergy.livecodescript.  

## Fire the Event from Global JavaScript

To send a request using a global JavaScript event, use the `ASYNergy.event` method like:  

```javascript
<script>

  ASYNergy.emit('name', '', '*Jane* **Doe**');

</script>
```  

See chapter [Global JavaScript Events](Global-JavaScript-Events) for more information.  