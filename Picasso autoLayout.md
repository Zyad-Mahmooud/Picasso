# Auto Layout adjustment

the idea is you can make your design and give it a fixed pixel values for margins, width and height, paddings then press *auto layout* and the algorithm takes your design and analyzes it and discover the relationship between these values and the actual viewport and the Container's coordinates and configer out what she gotta do like:

- oh, the width of this element is 356px and that's 27% of it's parent's width and this parent's width is 70% of the whole actual viewport's width because his direct parent is the body itself 🤔
- the same for font sizes
- the same for margins and any other numberical properties
- this is a Blind algorithm and the results are too generic but far now it's good enough for basic layouts
- the field still open for manual customizations by the css editor but yes it cares over the dirty job for you and give you a starting point instead of handing responsiveness manually from scratch
- is should be smart enough to decide when she can use a layout system life flexbox or grid if needed
- we can use `Paint.findRule({...})` to discover rules that contains specific conditions wich is useful for sheet analysis
- to get actual element's coordinates in real-time , the tool can dynamically change the canvas's Dimensions and get values in real-time and based on this inputs and some rules the system decides the perfect values, width, height, font sizes and paddings and margins all dynamically calculated and generated as actual media queries
````
 var flexibleContainers = Paint.findRule({
   value: "flex",
   prop: "display"
 });
 var grids = Paint.findRule({
   value: "grid",
   prop: "display"
 });
 var gridAreas = Paint.findRule({
   prop: "grid-area"
 })
````

- we can use `Paint.findRule` combined with `Paint.getMatched` to get much more advanced results


# Picasso hand-off

the hand-off are an algorithm that can modify DOM and CSSOM dynamically according to what she think is right based on the context if you dropped a button she says: the buttons style in this div are 1,2,3 I'll make it looks like the other buttons

same element in same div takes the same style of it's nearest brother if is the same type (div, button, header) in the same parent

or even analyze the context: this container are grid layout and the areas are a, b, c, d and a, c, d looks busy I'll make `grid-area` property of this item become `b` because it's the first available place a meet ✅

# designing presets

you can go to settings and export/import ruleset and it's a JSON-Based map that describes how the layout, colors, should looks like automatically by selectors

````
{
  "header button":{
    fontFamily: "cursive"
  },
  "div:has(button):not(div:has(input[type=\"submit\"]))":{
    backgroundColor: "black",
    color: "white",
    fontStyle: "italic"
  }
}
````

it's too generic but still powerful

# auto flexbox

if the parent has >= 4 items will be converted into row direction flexbox with 10px gap and if the total width of the all items are bigger than the parent's width the flex-direction will be column in condition if the parent's height are big enough