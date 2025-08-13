[Debouncing Input](#debouncing-input)  

[Lazy Updating](#lazy-updating)  

[Updating on Blur](#updating-on-blur)  

[Deferred Updating](#deferred-updating)  

[Deferred Updating Using Multiple Models](#deferred-updating-using-multiple-models)

---

ASYNergy can "bind" (or "synchronize") the current value of some HTML element (identified by an ASYNergy directive) with HTML enclosed by the "mutable" element's tags.  

**Example**  
The markup to be included in the view:  

```html
<div>
	<input asyn:model="message" type="text">
	<h1 asyn:mutable="message"></h1>
</div>
```

The associated revIgniter handler:  

```
command message
  rigAsynRespond "{{message}}"
end message
```
When the user types something into the input field, the innerText/innerHTML of the h1 element will automatically update.  

Internally, ASYNergy will listen for an input event on the "model" element, and when triggered, it will send an AJAX request to re-render the content of the h1 element with the new data.  

You can add `asyn:model` to any element that dispatches an input event.  

Common elements to use `asyn:model` on include:  

| Element Tag               |
| :------------------------ |
| `<input type="text">`     |
| `<input type="radio">`    |
| `<input type="checkbox">` |
| `<input type="range">`    |
| `<select>`                |
| `<textarea>`              |


## Debouncing Input

If you wish to override this default (or add it to a non-text input), ASYNergy offers a "debounce" modifier. If you want to apply a half-second debounce to an input, you would include the modifier like so:  

```html
<input asyn:model.debounce.500ms="name" type="text">
```

The default debounce is 150ms.  

## Lazy Updating

By default, ASYNergy sends a request to the server after every input event (or change in some cases). This is usually fine for things like `<select>` elements that don't typically fire rapid updates; however, this is often unnecessary for text fields that update as the user types.  

In those cases, use the lazy directive modifier to listen for the native change event.  

```html
<input asyn:model.lazy="message" type="text">
```

Now, the related "mutable" element will only be updated when the user clicks away from the input field.  

## Updating on Blur

To send a request when an input "model" element has lost focus, add the "blur" modifier:  

```html
<input type="text" name="email" asyn:model.blur="email">
```

## Deferred Updating

ASYNergy has a .defer modifier that batches data updates with the next network request. This is useful when the data does not need to be updated live.   

For example, given the following markup:  

```html
<input asyn:model.defer="query" type="text">
<button asyn:click="query">Search</button>
```

As the user types into the `<input>` field, no network requests will be sent. Even if the user clicks away from the input field and onto other fields on the page, no requests will be sent.  

When the user presses "Search", ASYNergy will send ONE network request that contains both the new "query" state AND the revIgniter handler "search" to be called.  

This can drastically cut down on network usage when it's not needed.  

## Deferred Updating Using Multiple Models

If there are multiple deferred "models", you must add an identifier `.<myIdentifier>` to the ASYNergy attribute value:  


```html
<input asyn:model.defer="query.searchtermA" type="text">
<input asyn:model.defer="query.searchtermB" type="text">
<button asyn:click="query">Search</button>
```

In your revIgniter controller, use the identifier enclosed in double curly braces as response data:  


```
rigAsynRespond "You searched for {{searchtermA}} and {{searchtermB}}"
```

Or use the ASYNergy library function `rigAsynElemData()` to get the values of the "model" elements:   

```
put rigAsynElemData("searchtermA") into tSearchTermA

put rigAsynElemData("searchtermB") into tSearchTermB
```

