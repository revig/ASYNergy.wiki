[Introduction](#introduction)  

[Passing (Model, Action) Parameters](#passing-model-action-Parameters)  

[Passing a (Model) Value](#passing-a-model-value)  

[Passing Values of Checkboxes or Radio Buttons](#passing-values-of-checkboxes-or-radio-buttons)  

---

## Introduction


You can fire ASYNergy events from JavaScript like:  

```javascript
<script>

    ASYNergy.emit('foo');

</script>
```

This fires an event like `asyn:model="foo"` or `asyn:click="foo"` and calls the revIgniter handler "foo". Of course, the HTML must contain a "mutable" element with an attribute like (in this case) `asyn:mutable="foo"` and a model or an action like:  

```html
<button asyn:click="foo">Update me</button>
```

Following the corresponding revIgniter handler:  

```
command foo
  
  rigAsynRespond "-" & the secs & "-"

end foo
```

## Passing (Model, Action) Parameters

You can send parameters with an event emission.  

```javascript
<script>

    ASYNergy.emit('foo', 'bar,baz');

</script>
```
This assumes that there is an element with an ASYNergy attribute with the same parameters in the attribute value.  

```html
<button asyn:click="foo('bar','baz')">Update me</button>
```

On the revIgniter side, the ASYNergy library function `rigAsynParams()` returns these parameters as an array.  

```
command foo
  local tParamsA
  
  put rigAsynParams() into tParamsA
  
  rigAsynRespond "-" & the secs & "-", , tParamsA
end foo
```

## Passing a (Model) Value

You can send values like "models" do:  

```javascript
<script>

	ASYNergy.emit('name', '', 'Jane Doe');

</script>
```	

The corresponding HTML element could look like:  


```html
<input asyn:model="name" type="text">
```


The revIgniter ASYNergy library function `rigAsynElemData()` returns this value:  


```
command name
	local tName
	
	put rigAsynElemData("name") into tName
		
	rigAsynRespond tName
end name
```

## Passing Values of Checkboxes or Radio Buttons


There is a fourth event parameter. Its argument is a boolean value used for checkboxes or radio buttons that have the corresponding ASYNergy attribute value.  


```javascript
<script>

	ASYNergy.emit('name', '', 'Jane Doe', true);

</script>
```	

To identify a specific radio button, use "model" parameters:  

```html
<input type="radio" name="myRadio" value="1" asyn:model="radio('radioA')"  checked="checked" />
<input type="radio" name="myRadio" value="2" asyn:model="radio('radioB')"  />
```

Add this parameter to the emit function:  

```javascript
<script>

	ASYNergy.emit('radio', 'radioB', '', true);

</script>
```	



