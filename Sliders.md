[The Controller](#the-controller)  

[The View](#the-view)  

[Calling the Controller Handlers from Global JavaScript](#calling-the-controller-handlers-from-global-javascript)  

---

The following script uses 2 examples to show how sliders are handled.  

The first one demonstrates how the currently displayed slider value can be updated in real time without constantly sending requests while the user moves the slider. A request is only sent when the user releases the slider.  

The second one demonstrates how to change the letter spacing of a test string using a range slider.  

## The Controller

The controller `asynSlider.lc` loads the ASYNergy library and the `asynSliderView.lc` view, and prepares an array with values for the letter spacing used by the second slider, which can be used to set the letter spacing of a test string.  
  

```
<?lc

put "asynSlider,index,slider,spacingSlider" into gControllerHandlers
local sSpacingA

command asynSlider
  rigLoaderLoadLibrary "ASYNergy"
  
  # PREPARE THE LETTER SPACING ARRAY
  # USED BY THE LETTER SPACING SLIDER
  put "0 -0.5em;1 0.025em;2 0.050em;3 0.075em;4 0.150em;5 0.500em;6 0.750em;7 1em" into sSpacingA
  split sSpacingA by ";" and space
end asynSlider


command index
  # LOAD THE VIEW FILE
  get rigLoadView("asyn/asynSliderView")
end index


command slider
  local tResponse

  put rigAsynElemData("slider") & "%" into tResponse
  rigAsynRespond tResponse
end slider


command spacingSlider
  local tResponse, tVal

  put rigAsynElemData("spacingSlider") into tVal
  put "<span style=" & quote & "letter-spacing:" & sSpacingA[tVal] & ";" & quote & \
  ">Letter Spacing</span><span style=" & quote & "letter-spacing:0.025em;" & quote & \
  ">&nbsp;" & sSpacingA[tVal] & "</span>"  into tResponse

  rigAsynRespond tResponse
end spacingSlider
```

The `slider` handler does nothing more than return the value of the slider with a percentage sign appended.  
The `spacingSlider ` handler returns the markup for the test string including the inline style for letter spacing. The value of the slider sent by the client is used as the array key of the “sSpacingA” array to define the value for the letter spacing of the test string.  

## The View

The view includes the two range sliders as mentioned above.  

The `gData` variable `[[gData["asynergyScript"] ]]` is used to load the ASYNergy JavaScript framework.  

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
  </head>

  <body>

    <div>
      <input asyn:model.lazy="slider('displayValue','%')" type="range" min="1" max="100" value="50" style="width:300px;"><span asyn:mutable="slider" style="position:absolute;margin-left:20px;">50%</span>
    </div>
    
    
    <div style="float: left;margin-right: 20px;">
      <input asyn:model="spacingSlider" type="range" min="0" max="7" value="1" style="width:300px;">
    </div>
    
    
    <div>
      <p asyn:mutable="spacingSlider" style="margin:0;"><span style="letter-spacing: 0.025em">Letter Spacing</span> <span style="letter-spacing: 0.025em">&nbsp;0.025em</span></p>
    </div>

    [[gData["asynergyScript"] ]]
  </body>
</html>
```

When the user moves the first slider, no request is sent to the server, but the displayed slider value is simply updated continuously. Only when the user releases the slider is a request sent that calls the `slider` handler. In this case, it just returns the slider value with a percentage sign appended.  
Please note the use of the lazy directive modifier in combination with the "displayValue" parameter. This instructs ASYNergy to continuously display the slider value in the corresponding mutable element without sending requests until the user releases the slider, triggering a request to the server. The optional second parameter is used by ASYNergy to determine the string that is appended to the slider value.  

The second slider is used to change the letter spacing of the test string by sending the slider value and replacing the markup of the test string with the markup found in the response data.  

## Calling the Controller Handlers from Global JavaScript

To call the `slider` handler of the revIgniter controller from global JavaScript, use the `ASYNergy.emit` method, such as:  

```javascript
<script>

  ASYNergy.emit('slider', 'displayValue,%', '89');

</script>
```

Adapted from the example above, you need to include the two parameters as a comma-delimited list as the second argument. The third argument specifies the slider value.  

To call the `spacingSlider ` handler from global JavaScript, use the `ASYNergy.emit` method, such as:  


```javascript
<script>

  ASYNergy.emit('spacingSlider', '', '5');

</script>
```

Here too, the third argument specifies the value of the slider.  