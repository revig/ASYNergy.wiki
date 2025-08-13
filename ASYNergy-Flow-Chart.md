The following graphic illustrates how data flows when a revIgniter web app uses the ASYNergy framework.  
[[https://github.com/revig/revigniter/blob/develop/userGuide/images/asynergyflowchartGH.png|alt=ASYNergy Flow Chart]]  

1. revIgniter renders the initial output, including ASYNergy element attributes/name-value pairs called directives like `asyn:click="foo"`, `asyn:model="bar"`, etc.  
2. When the content is on the page and in the browser, ASYNergy's JavaScript is initialized, and the ASYNergy.start() method is called. Then ASYNergy walks through all the DOM nodes and looks for any ASYNergy directives. When ASYNergy sees elements that include these directives, it registers corresponding event listeners on such elements, with a handler that triggers an AJAX request to the server.  
3. When an interaction occurs, ASYNergy makes an AJAX request to the server with the updated data.  
4. The server re-renders the affected HTML segment and responds with the new HTML.  
5. ASYNergy then mutates the DOM according to the things that changed.  