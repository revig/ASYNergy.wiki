"models" and "actions" can have parameters that are sent to your controller. Parameters are enclosed in parentheses, enclosed in single quotes, and separated by commas.  

```html
<button asyn:click="alterNumber('-','5')">-</button>
```

```html
<form action="https://foo.gov/fooForm/resetName" method="post" asyn:submit.prevent="resetName('Bingo Bingo')">
```

```html
<input type="radio" name="myRadio" value="1" asyn:model="radio('radioA')"  checked="checked" />
<input type="radio" name="myRadio" value="2" asyn:model="radio('radioB')"  />
```

You can use parameters to specify which "mutable" elements should be addressed. If you pass these parameters to the third parameter of the revIgniter `rigAsynRespond` handler, only "mutable" elements whose id attribute values match the values specified in the parameter array will be addressed.  

```html
<button asyn:click="foo('bar','baz')">Update two</button>
```

The HTML code above calls the "foo" handler of your controller:  

```
command foo
  local tParamsA
  
  put rigAsynParams() into tParamsA
  
  rigAsynRespond "-" & the secs & "-", , tParamsA
end foo
```

Now the HTML enclosed by tags of "mutable" elements that have an id-attribute value of "bar" or "baz" is subject to change.  


To address "mutable" elements depending on the values of their ASYNergy attribute, pass these values as parameters to the fourth parameter of the revIgniter `rigAsynRespond` handler.  

```html
<button asyn:click="updateAll('foo','test')">Update all</button>
```

The HTML code above calls the "updateAll" handler of your controller:  

```
command updateAll
  local tParamsA
  
  put rigAsynParams() into tParamsA
  
  rigAsynRespond "-" & the secs & "-", , , tParamsA
end updateAll
```

This addresses all "mutable" elements that have ASYNergy attribute values like "foo" or "test".  