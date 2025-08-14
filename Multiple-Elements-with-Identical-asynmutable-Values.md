[The Controller](#the-controller)  

[The View](#the-view)  

[Update two Mutable Elements at Once](#update-two-mutable-elements-at-once)  

[Update all Mutable Elements](#update-all-mutable-elements)  

[Calling Controller Handlers from Global JavaScript](#calling-controller-handlers-from-global-javascript)  

---

This example shows how to address a specific "mutable" element when there are multiple "mutable" elements that have identical `asyn:mutable` attribute values.  

## The Controller

The `asynMutables.lc` controller loads the ASYNergy library and a view named `asynMutablesView.lc`. The `index` handler initially sets the value of the `gData["secs"]` variable to the current time in seconds. A handler called "foo" sends the time in seconds to the client.  


```
<?lc

put "asynMutables,index,foo" into gControllerHandlers


command asynMutables
  rigLoaderLoadLibrary "ASYNergy"
end asynMutables


command index
  put "-" & the secs & "-" into gData["secs"]

  get rigLoadView("asynMutablesView")
end index


command foo
  local tParamsA
  
  put rigAsynParams() into tParamsA
  
  rigAsynRespond "-" & the secs & "-", , tParamsA
end foo
```

The third parameter of the `rigAsynRespond` handler can be a string or an array consisting of "mutable" element IDs. It defines the particular "mutable" elements that should be addressed by the response.  

## The View

The view `asynMutablesView.lc` contains 3 buttons and 4 paragraphs with an `asyn:mutable` attribute. These attributes all have the same value "foo". All "mutable" elements have an `id` attribute. The values of the `asyn:click` attributes of the buttons include parameters that correspond to the IDs of the "mutable" element IDs.  


```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
</head>

  <body>

    <div style="float: left;margin-right: 20px;">
      <button asyn:click="foo('baz')">Update me</button>
    </div>

    <div>
      <p asyn:mutable="foo" id="baz">[[gData["secs"] ]]</p>
    </div>
  
    <div style="float: left;margin-right: 20px;">
      <button asyn:click="foo('bar')">Update me</button>
    </div>

    <div>
      <p asyn:mutable="foo" id="bar">[[gData["secs"] ]]</p>
    </div>

    <div style="float: left;margin-right: 20px;">
      <button asyn:click="foo('foo')">Update me</button>
    </div>

    <div>
      <p asyn:mutable="foo" id="foo">[[gData["secs"] ]]</p>
    </div>

    <div>
      <p asyn:mutable="test">[[gData["secs"] ]]</p>
    </div>    

    [[gData["asynergyScript"] ]]
  </body>
</html>
```
When the user clicks on one of the buttons, the content of the corresponding "mutable" element is updated.  

## Update two Mutable Elements at Once

Now suppose we want to update two specific "mutable" elements at the same time. So, let's add another button right before the `[[gData["asynergyScript"] ]]` variable.  

```html
  <hr>
  
  <div style="float: left;margin-right: 20px;">
    <button asyn:click="foo('bar','baz')">Update two</button>
  </div>
```

The value of the `asyn:click` attribute of this button has two parameters "bar" and "baz".  
Now when the user clicks on this button, the "mutable" elements with ID "bar" and "baz" are updated.  


## Update all Mutable Elements

To show how to update all "mutable" elements simultaneously, even if their `asyn:mutable` attributes have different values, add the following code to the controller:  

```
command updateAll
  local tParamsA
  
  put rigAsynParams() into tParamsA
  
  rigAsynRespond "-" & the secs & "-", , , tParamsA
end updateAll
```

The fourth parameter of the `rigAsynRespond` handler can be a string or an array consisting of the `asyn:mutable` attribute values of the "mutable" elements. It defines all the "mutable" elements that should be addressed by the response.  

We need one more button, so add the following HTML code to the view right before the `[[gData["asynergyScript"] ]]` variable:  

```html
  <div>
    <button asyn:click="updateAll('foo','test')">Update all</button>
  </div>
```

The value of the `asyn:click` attribute of the "Update all" button includes two parameters, "foo" and "test". These correspond to the values of the `asyn:mutable` attribute of all "mutable" elements on the page.  

When the user clicks on the "Update all" button, all "mutable" elements are updated.  

## Calling Controller Handlers from Global JavaScript

To call the `foo` handler of the revIgniter controller from global JavaScript, use the `ASYNergy.emit` method, such as:

```javascript
<script>

  ASYNergy.emit('foo', 'bar,baz');

</script>
```

To call the `updateAll` handler from global JavaScript, use the `ASYNergy.emit` method, such as:  

```javascript
<script>

  ASYNergy.emit('updateAll', 'foo,test');

</script>
```

