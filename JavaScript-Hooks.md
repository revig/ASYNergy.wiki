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

        ASYNergy.hook('message.sent', (agent) => {
          console.log("hook message.sent", agent);
        });

        ASYNergy.hook('element.updating', () => {
          console.log("hook element.updating");
        });

        ASYNergy.hook('element.updated', (mutableEl) => {
          console.log("hook element.updated", mutableEl);
        });

        ASYNergy.hook('message.processed', (mutableEl, agent) => {
          console.log("hook message.processed", mutableEl, agent);
        });

    });

</script>
```

The argument of the function parameter named "agent" is the "model" element object including additional properties like asynPayload, actionType, agentID etc.  

The argument of the function parameter named "mutableEl" is the "mutable" element object.  

