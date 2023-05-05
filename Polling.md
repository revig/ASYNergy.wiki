[Introduction](#introduction)  

[Polling in the Background](#polling-in-the-background)  

[Polling Only when Element is Visible](#polling-only-when-element-is-visible)  

---

## Introduction

Polling for changes over Ajax is a lightweight, simpler alternative to any WebSocket strategy.  

ASYNergy offers a directive called `asyn:poll` that, when added to an element, will refresh the HTML enclosed by the "mutable" element’s tags every 2s.  


```html
<div asyn:poll="foo">

  <p asyn:mutable="foo">[[gData["secs"] ]]</p>
	
</div>
```

You can customize the frequency by passing a directive modifier like `4000ms`. For example:  


```html
<div asyn:poll.4000ms="foo">

  <p asyn:mutable="foo">[[gData["secs"] ]]</p>
	
</div>
```

## Polling in the Background

ASYNergy reduces polling when the browser tab is in the background so that it doesn't bog down the server with AJAX requests unnecessarily. Only about 5% of the expected polling requests are kept.  

If you'd like to keep polling at the normal rate even while the tab is in the background, you can use the `keep-alive` modifier:  


```html
<div asyn:poll.keep-alive.4000ms="foo">

  <p asyn:mutable="foo">[[gData["secs"] ]]</p>
	
</div>
```

## Polling Only when Element is Visible

If your "mutable" element isn't always visible in the browser's viewport (further down the page for example), you can opt to only poll the server when an element is visible by adding the `visible` modifier to `asyn:poll`. For example:  


```html
<div asyn:poll.visible.4000ms="foo">

  <p asyn:mutable="foo">[[gData["secs"] ]]</p>
	
</div>
```


