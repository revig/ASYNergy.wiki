You can fire ASYNergy events from JavaScript like:  

```javascript
<script>

    ASYNergy.emit('foo');

</script>
```

This fires an event like `asyn:click="foo"` and calls the revIgniter handler "foo". Of course, the HTML must contain a "mutable" element with an attribute like (in this case) `asyn:mutable="foo"` and a model or an action like  

```html
<button asyn:click="foo">Update me</button>
```

The corresponding revIgniter handler would look like:  

```
command foo
  
  rigAsynRespond "-" & the secs & "-"

end foo
```

## Passing Parameters
