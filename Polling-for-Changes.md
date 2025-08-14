[The Controller](#the-controller)  

[The View](#the-view)  

[Stop or Start from Global JavaScript](#stop-or-start-from-global-javascript)  


---

This example shows how to automatically send requests to the server at an arbitrary time interval.  

In this case, ASYNergy sends a request to the server every 4 seconds. The seconds (since January 1, 1970) are displayed in response.  

## The Controller

Following is the controller called `asynPolling.lc`.  


```
<?lc

put "asynPolling,index,foo" into gControllerHandlers


command asynPolling
  rigLoaderLoadLibrary "ASYNergy"
end asynPolling


command index
  # SET THE INITIAL VALUE
  put "-" & the secs & "-" into gData["secs"]

  get rigLoadView("asynPollingView")
end index


command foo
  rigAsynRespond "-" & the secs & "-"
end foo
```

The controller doesn't do much. It just loads the ASYNergy library, stores an initial value (the secs) in a `gData` variable, and loads the view file `asynPollingView.lc`.  When there is a request that calls the `foo` handler, the controller responds with the current number of seconds.  

## The View

Name the view file `asynPollingView.lc` and add the following HTML code:  

```html
<!DOCTYPE html>
<html>
  <head>
	  <meta charset="utf-8">
  </head>

  <body>

    <div asyn:poll.4000ms="foo">
    
      <p asyn:mutable="foo">[[gData["secs"] ]]</p>

    </div>

    [[gData["asynergyScript"] ]]
  </body>
</html>
```

The initial value is in `[[gData["secs"] ]]`, the `gData` variable `[[gData["asynergyScript"] ]]` is used to load the ASYNergy JavaScript framework.  

The `asyn:poll.4000ms="foo"` directive instructs the ASYNergy JavaScript framework to send a request to the server every 4 seconds that calls the controller handler `foo`.  

## Stop or Start from Global JavaScript

You can stop the ASYNergy JavaScript framework from global JavaScript using the `ASYNergy.stop()` method. To restart the framework (polling in this case), use the `ASYNergy.start()` method.  

See chapter [Global JavaScript Events](Global-JavaScript-Events) for more information.  