revIgniter's cross-site request forgery (CSRF) protection also works with ASYNergy.  

Use the revIgniter function `rigHiddenCSRFtoken()` to include a CSRF token in your view file. revIgniter automatically adds an ASYNergy attribute `asyn:csrf` to the hidden input field, which causes ASYNergy to append the token to the payload to be sent to the server.  

```html
<input type="hidden" name="myCsrfToken" asyn:csrf="myCsrfToken" value="9b40523d-9bb0-4d14-a22c-5096c8481067" />
```

