ASYNergy supports calling LiveCode functions via the ASYNergy attribute of "mutable" elements.  

Just append the function name to the attribute value, e.g. `"foo.toUpper"`. The following example converts a string to all uppercase letters:  



```html
<p>Hello <span asyn:mutable="name.toUpper"></span></p>
```

Below is an example that translates a Markdown string to XHTML:  


```html
<p>Hello &nbsp;</p><div asyn:mutable="name.mergMarkdownToXHTML"></div>
```

The corresponding revIgniter code looks like this:

```
command name

  rigAsynRespond "{{name}}"

end name
```

The revIgniter ASYNergy library currently supports 112 LiveCode functions that can be applied. You can find the list of these function names in the revIgniter library ASYNergy.livecodescript.  
