[Introduction](#introduction)  

[Passing Action Parameters](#Passing-action-parameters)  

---

## Introduction

Actions in ASYNergy are used to easily listen to page interactions, and call a handler of your revIgniter controller (re-rendering the affected HTML segment).  

Here's the basic usage. The HTML:   

```html
<button asyn:click="resetName">Reset Name</button>
```

The revIgniter handler:  
 
```
command resetName
  -- do something
end resetName
```  

Here are some common events you may need to listen for:  

|Event  |Directive   |
|:------|:-----------|
|click  |asyn:click  |
|keydown|asyn:keydown|
|submit |asyn:submit |


Following a few examples of each in HTML:  

```html
<button asyn:click="doSomething">Do Something</button>
```

```html
<input asyn:keydown.enter="doSomething">
```

```html
<form asyn:submit.prevent="signup">

    ...

    <button>Register</button>
</form>
```
Like the above example using `asyn:submit.prevent` directly at the form opening tag will generate "readonly" properties for all HTML elements inside the form during the requests.  

## Passing Action Parameters
