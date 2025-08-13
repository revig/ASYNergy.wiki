ASYNergy provides an `asyn:transmit` directive that allows the values of any element to be added to the payload. This works even if the ASYNergy attribute value of the element is different from the attribute value of the "mutable" element.  


```html
<input type="checkbox" value="loud" asyn:transmit="loudCB" />
```

The `rigAsynElemData()` function of the revIgniter ASYNergy library returns the `value`, `innerText`, `innerHtml`, etc., of elements that have an `asyn:model` directive, as well as elements that have an `asyn:transmit` directive.  


```
if rigAsynElemData("loudCB") is "loud" then

  put tResponse & "!" into tResponse
	
end if
```

