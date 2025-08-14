
[The Controller](#the-controller)  

[The View](#the-view)  

[Calling the Controller Handler from Global JavaScript](#calling-the-controller-handler-from-global-javascript)  

---

This example shows how user input is modified while typing and how default values can be set using URI data.  

## The Controller

The controller `asynInput.lc` loads the ASYNergy library and a view named `asynInputView.lc`. The `index` handler sets the initial value of the `gData["theName"]` variable either to the third URI segment, if there is one, or to "NAME". A `name` handler converts the user input to all uppercase letters and sends it to the client.  


```
<?lc

put "asynInput,index,name" into gControllerHandlers
local sMutableVal


command asynInput
  rigLoaderLoadLibrary "ASYNergy"
end asynInput


command index
  # USING https://example.com/asynHooks/index/JANE
  # gData["theName"] IS "JANE", OTHERWISE THE DEFAULT
  # VALUE IS "NAME"
  put rigFetchSegment(3, "NAME") into gData["theName"]

  get rigLoadView("asynInputView")
end index


command name
  local tMutableVal
	
  put toUpper(rigAsynElemData("name")) into tMutableVal
    
  rigAsynRespond tMutableVal, "name"
end name
```

The second parameter of the "rigAsynRespond" handler defines the "model" to be synced with the "mutable" element, "name" is the value of the `id` attribute of the `<input>` field.  


## The View

This view `asynInputView.lc` contains an `<input>` field as "model" and a `<span>` element with an `asyn:mutable` directive.  

The `gData` variable `[[gData["asynergyScript"] ]]` is used to load the ASYNergy JavaScript framework.  

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
  </head>

  <body>

    <div style="float: left;margin-right: 20px;">

      <input asyn:model="name" type="text" value='[[gData["theName"] ]]' id="name">

    </div>
        
    <div>
      <p>Hello <span asyn:mutable="name">[[gData["theName"] ]]</span></p>
    </div>

    [[gData["asynergyScript"] ]]
  </body>
</html>
```
When the user types in the `<input>` field, its text is set to all uppercase letters and the content of the "mutable" element is updated.  


## Calling the Controller Handler from Global JavaScript

To call the `name` handler of the revIgniter controller from global JavaScript, use the `ASYNergy.emit` method, such as:

```javascript
<script>

  ASYNergy.emit('name', '', 'John Doe');

</script>
```
The third parameter sets the "model" value to "John Doe".  