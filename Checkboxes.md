[The Controller](#the-controller)  

[The View](#the-view)  

[One Variant](#one-variant)  

[Calling the Controller Handler from Global JavaScript](#calling-the-controller-handler-from-global-javascript)  

---

This example shows how to use checkboxes to send requests.  

## The Controller

The controller `asynCheckbox.lc` loads the ASYNergy library and the `asynCheckboxView.lc` view. There is a handler `name` that processes requests triggered by entering text into an `<input>` field or by clicking a checkbox.  

```
<?lc

put "asynCheckbox,index,name" into gControllerHandlers


command asynCheckbox
  rigLoaderLoadLibrary "ASYNergy"
end asynCheckbox


command index
	get rigLoadView("asynCheckboxView")
end index


command name
  local tResponse

  put rigAsynElemData("transmittedInput") into tResponse
  
  if rigAsynElemData("loudCB") is "loud" then
    put tResponse & "!" into tResponse
    
  else
    if char -1 of tResponse is "!" then
      put char 1 to -2 of tResponse into tResponse
    end if
  end if

  rigAsynRespond tResponse
end name
```

The `name` handler gets the value of the `<input>` field using the `rigAsynElemData()` function and adds an exclamation mark to the text entered in the `<input>` field, depending on whether the checkbox is checked or not. If the checkbox is checked, its value is "loud"; if not, the value is false.  

Here we use the `asyn:transmit` directive, instead of the `asyn:model` directive, to retrieve the values of the `<input>` field and the checkbox, since their `asyn:model` attribute values are necessarily identical, making it difficult to distinguish these two elements, so we switch to the respective `asyn:transmit` directive.  


## The View

The view includes an `<input>` field, a checkbox, and a paragraph with a `<span>` element that has an `asyn:mutable` directive.  

The `gData` variable `[[gData["asynergyScript"] ]]` is used to load the ASYNergy JavaScript framework.  

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
  </head>

  <body>

    <div style="float: left;margin-right: 20px;">
		
      <input asyn:model="name" asyn:transmit="transmittedInput" type="text">
			
      <input asyn:model="name" asyn:transmit="loudCB" name="checkbox" value="loud" type="checkbox">
			
    </div>
        
    <div>
      <p>Hello <span asyn:mutable="name"></span></p>
    </div>

    [[gData["asynergyScript"] ]]
  </body>
</html>
```

As the user types into the `<input>` field, requests are sent to the server calling the `name` handler to update the text enclosed by the `<span>` element. Clicking the checkbox calls the same handler (as you can see from the directive value), which then sends a response to the client adding an  exclamation mark to this text.   

## One Variant

Further above, the issue of the identical attribute values was pointed out. Another way to work around this issue, assuming a checkbox is involved, is to add an `asyn:transmit` directive to the "mutable" element. This way, the `asyn:transmit` directive of the `<input>` element is not needed. The value of the `asyn:transmit` attribute of the "mutable" element is arbitrary. Then the `name` handler should use the value of the `asyn:model` attribute as a parameter for the `rigAsynElemData()` function to get the value of the `<input>` element.  

For this to work, we need to replace the following line of the `name` handler  

```
put rigAsynElemData("transmittedInput") into tResponse`
```

with  

```
put rigAsynElemData("name") into tResponse`
```

Regarding the view we need to replace  

```html
<input asyn:model="name" asyn:transmit="transmittedInput" type="text">
```

with  

```html
<input asyn:model="name" type="text">
```

and  

```html
<p>Hello <span asyn:mutable="name"></span></p>
```

with  

```html
<p>Hello <span asyn:mutable="name" asyn:transmit="transmittedMutable"></span></p>
```


## Calling the Controller Handler from Global JavaScript

To call the `name` handler of the revIgniter controller from global JavaScript, use the `ASYNergy.emit` method, such as:  

```javascript
<script>

  ASYNergy.emit('name', '', 'Jane', true);

</script>
```

The argument of the third event parameter is the value that will be added to the payload of the request as a "model" value.  

The argument of the fourth event parameter is a boolean value used for checkboxes or radio buttons that have the corresponding ASYNergy attribute value.  