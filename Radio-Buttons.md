[The Controller](#the-controller)  

[The View](#the-view)  

[Calling the Controller Handler from Global JavaScript](#calling-the-controller-handler-from-global-javascript)  

---

This example shows how to use ASYNergy with Radio Buttons.    

## The Controller

The `asynRadio.lc` controller loads the ASYNergy library and a view named `asynRadioView.lc`. The `index` handler stores the value of the checked radio button in the `gData["radio"]` variable. There is a `radio` handler that simply adds the value of the checked radio button to the response.  


```
<?lc

put "asynRadio,index,radio" into gControllerHandlers


command asynRadio
  rigLoaderLoadLibrary "ASYNergy"
end asynRadio


command index
  put "1" into gData["radio"]

  get rigLoadView("asynRadioView")
end index


command radio
  rigAsynRespond "{{radio}}"
end radio
```


## The View

The view contains three radio buttons, a `<span>` element with an `asyn:mutable` directive, and the `gData` variable `[[gData["asynergyScript"] ]]` that is used to load the ASYNergy JavaScript framework.  

```html
<!DOCTYPE html>
<html lang="en" dir="ltr">
<head>
	<meta charset="utf-8">
</head>

  <body>

    <input type="radio" name="myRadio" value="1" asyn:model="radio"  checked="checked" />
    <input type="radio" name="myRadio" value="2" asyn:model="radio" />
    <input type="radio" name="myRadio" value="3" asyn:model="radio" />
      
    <p>Radio Button: <span asyn:mutable="radio">[[gData["radio"] ]]</span></p>

    [[gData["asynergyScript"] ]]
  </body>
</html>
```
When the user clicks on one of the radio buttons, a request is sent to the server including the value of the respective radio button and the value of the `asyn:model` attribute, which is "radio". This means that the `radio` handler is called, which returns the value of the radio button to exchange the content enclosed by the "mutable" element with it.  

## Calling the Controller Handler from Global JavaScript

To call the `radio` handler from global JavaScript, the `asyn:model` attributes of the radio buttons must have different parameters like `radioA`, `radioB`, etc. So, the HTML code of the radio buttons should look like:  

```html
<input type="radio" name="myRadio" value="1" asyn:model="radio('radioA')"  checked="checked" />
<input type="radio" name="myRadio" value="2" asyn:model="radio('radioB')" />
<input type="radio" name="myRadio" value="3" asyn:model="radio('radioC')" />
```
Now you can use the `ASYNergy.emit` method, such as:

```javascript
<script>

  ASYNergy.emit('radio', 'radioC', '', true);

</script>
```
This sets the content enclosed by the `asyn:mutable` `<span>` element to the value of the third radio button. The argument of the fourth event parameter is a boolean value used for checkboxes or radio buttons.  
