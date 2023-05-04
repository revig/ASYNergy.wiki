ASYNergy allows Javascript to be executed on certain events.  

|Hooks|Description|
|:----|:----------|
|message.sent|Called when an ASYNergy update triggers a message sent to the server via AJAX.|
|element.updating|Called before ASYNergy updates an element after a network roundtrip.|
|element.updated|Called after ASYNergy updates an element after a network roundtrip.|
|message.processed|Called after ASYNergy processes all side effects from a message.|

**Examples:**  


```javascript
<script>

    document.addEventListener("DOMContentLoaded", () => {

        ASYNergy.hook('message.sent', (el, agent) => {
          console.log("hook message.sent", el, agent);
        });

        ASYNergy.hook('element.updating', () => {
          console.log("hook element.updating");
        });

        ASYNergy.hook('element.updated', (el) => {
          console.log("hook element.updated", el);
        });

        ASYNergy.hook('message.processed', (el, agent) => {
          console.log("hook message.processed", el, agent);
        });

    });

</script>
```

