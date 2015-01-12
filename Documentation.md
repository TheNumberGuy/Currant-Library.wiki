This page documents all available functions in the latest version of Currant Library (v1.0.0).

This documentation assumes that your browser has a `console.log()` function that writes text somewhere for debugging purposes. The text in comments after a `console.log()` function call shows what is logged to the console at that moment. For example:
```javascript
var x = 2+2;
console.log("Result: ", x); // Result: 4
```

## List of all functions

#### General functions
[get(id)](#getid)  
[isString(variable)](#isstringvariable)  
[elem(arg)](#elemarg)  
[val(str,diff,unit)](#valstrdiffunit)
#### CSS & appearance functions
[show(arg)](#showarg)  
[hide(arg)](#hidearg)  
[displayBlock(arg)](#displayblockarg)  
[displayInline(arg)](#displayinlinearg)  
[displayInlineBlock(arg)](#displayinlineblockarg)  
[visible(arg)](#visiblearg)  
[hidden(arg)](#hiddenarg)
#### Other functions
[addEvent(obj, event, fn)](#addeventobj-event-fn)  
[addScript(path, body)](#addscriptpath-body)

# General functions

## get(id)
Gets the element with the specified id.
#### Parameters
`id` (string expected) — The id of the element.
#### Return value
Element with the specified id (`id`), if it exists.  
`null` if an element with the specified id doesn't exist.
#### Example
Assuming there is an element with id `"myDiv"` which contains the text `Hello world!`:
```javascript
var el = get("myDiv");
console.log("Id of the div: ", el.id); // Id of the div: myDiv
console.log("Content of the div: ", el.innerHTML); // Content of the div: Hello world!

// Also works like this:
console.log("Id of the div: ", get("myDiv").id); // Id of the div: myDiv
console.log("Content of the div: ", get("myDiv").innerHTML); // Content of the div: Hello world!
```
You can also use this function to check if an element exists.  
Assuming there is an element with id `"myDiv"` and there is no element with id `"yourDiv"`:
```javascript
if ( get("myDiv")    ) console.log("Element exists"); // Element exists
if ( !get("yourDiv") ) console.log("Element doesn't exist"); // Element doesn't exist
```

## isString(variable)
Checks if the argument is a string.
#### Parameters
`variable` (can be anything) — The argument to check.
#### Return value
`true`, if `variable` is a string.  
`false`, if `variable` is not a string.
#### Example
```javascript
var x = "This is a string";
var y = 3.14;
console.log( isString(x)              ); // true
console.log( isString(y)              ); // false
console.log( isString("Hello world!") ); // true
console.log( isString("123")          ); // true
console.log( isString("")             ); // true
console.log( isString(123)            ); // false
console.log( isString(true)           ); // false
console.log( isString(function() {})  ); // false
console.log( isString(null)           ); // false
console.log( isString()               ); // false
// Note that isString() is the same as isString(undefined)
```

## elem(arg)
Tries to get an element. (see Return value and Example sections for details)
#### Parameters
`arg` (can be anything) — The argument to use.
#### Return value
An element with id `arg`, if `arg` is a string.  
`arg`, if it is an element.  
`false`, if `arg` is something else.
#### Example
Note: If you know that the passed argument is a string, you should use `get(id)` instead. However, if you're not sure, you can use `elem(arg)` to make sure that you'll get an element in the end (no matter if you pass a string or an element to `elem(arg)`).  
Assuming there is an element with id `"myDiv"` which contains the text `Hello world!`:
```javascript
var x = "myDiv";
var y = get("myDiv");
console.log(elem(x).innerHTML); // Hello world!
console.log(elem(y).innerHTML); // Hello world!
```
Just like `get(id)`, you can also use this function to check if an element exists.  
Assuming there is an element with id `"myDiv"` and there is no element with id `"yourDiv"`:
```javascript
if ( elem("myDiv")    ) console.log("Element exists"); // Element exists
if ( !elem("yourDiv") ) console.log("Element doesn't exist"); // Element doesn't exist
```

## val(str,diff,unit)
Changes the value of a given quantity. Useful for changing CSS values, like in the example below.
#### Parameters
`str` (string expected) — The string containing the original quantity.  
`diff` (number expected) — The amount by which the numerical quantity is increased.  
`unit` (string expected) — The unit that the quantity is measured in.
#### Return value
A string containing the changed quantity.
#### Example
```javascript
var oldWeight = "1.2 kg";
var newWeight = val( oldWeight, 0.3, " kg" ); // new weight = old weight + 0.3 kg
console.log("New weight: ", newWeight); // New weight: 1.5 kg
```
You might find this function useful for changing CSS values, like in the example below.  
Assuming there is an element with id `"myDiv"` which has the `style.width` value of `"100px"`:
```javascript
var el = get("myDiv");
console.log("Width: ", el.style.width); // Width: 100px
var oldWidth = el.style.width;
el.style.width = val( oldWidth, -10, "px" ); // new width = old width - 10 px
console.log("Width: ", el.style.width); // Width: 90px
```

# CSS & appearance functions

## show(arg)
If `arg` has been hidden using `hide(arg)` before, its CSS `display` property value is restored.
#### Parameters
`arg` (can be anything) — The element to display, or its id. (will be checked using `elem(arg)`)
#### Return value
`true`, if `display` property value was successfully restored.  
`false`, if previously used `display` property value could not be found.  
`undefined`, if `arg` or an element with id `arg` does not exist.
#### Example
Assuming there is an element with id `"myDiv"` which has the `style.display` value of `"inline-block"`:
```javascript
var el = get("myDiv");
console.log("Display value: ", el.style.display); // Display value: inline-block
hide(el);
console.log("Display value: ", el.style.display); // Display value: none
show(el);
console.log("Display value: ", el.style.display); // Display value: inline-block
```

## hide(arg)
Hides `arg`. Saves its CSS `display` property before so it can be restored with `show(arg)` later.
#### Parameters
`arg` (can be anything) — The element to hide, or its id. (will be checked using `elem(arg)`)
#### Return value
default value (`undefined`) (otherwise)
#### Example
Assuming there is an element with id `"myDiv"` which has the `style.display` value of `"inline-block"`:
```javascript
var el = get("myDiv");
console.log("Display value: ", el.style.display); // Display value: inline-block
hide(el);
console.log("Display value: ", el.style.display); // Display value: none
show(el);
console.log("Display value: ", el.style.display); // Display value: inline-block
```

## displayBlock(arg)
Sets the CSS `display` property of `arg` to `"block"`.
#### Parameters
`arg` (can be anything) — The element which you want to display, or its id. (will be checked using `elem(arg)`)
#### Return value
default value (`undefined`)
#### Example
Assuming there is an element with id `"myDiv"` which has the `style.display` value of `"inline"`:
```javascript
var el = get("myDiv");
console.log("Display value: ", el.style.display); // Display value: inline
displayBlock(el);
console.log("Display value: ", el.style.display); // Display value: block
```
This function is useful for manually setting the `style.display` property, if trying to restore it with `show(arg)` was unsuccessful.  
Assuming there is an element with id `"myDiv"` which has the `style.display` value of `"none"` and has not been hidden with `hide(arg)` before:
```javascript
var el = get("myDiv");
console.log("Display value: ", el.style.display); // Display value: none
if (show(el) === false) {
	displayBlock(el); // forces displaying the element
	console.log("Display value: ", el.style.display); // Display value: block
}
```

## displayInline(arg)
Sets the CSS `display` property of `arg` to `"inline"`.
#### Parameters
`arg` (can be anything) — The element which you want to display, or its id. (will be checked using `elem(arg)`)
#### Return value
default value (`undefined`)
#### Example
Assuming there is an element with id `"myDiv"` which has the `style.display` value of `"block"`:
```javascript
var el = get("myDiv");
console.log("Display value: ", el.style.display); // Display value: block
displayInline(el);
console.log("Display value: ", el.style.display); // Display value: inline
```
This function is useful for manually setting the `style.display` property, if trying to restore it with `show(arg)` was unsuccessful.  
Assuming there is an element with id `"myDiv"` which has the `style.display` value of `"none"` and has not been hidden with `hide(arg)` before:
```javascript
var el = get("myDiv");
console.log("Display value: ", el.style.display); // Display value: none
if (show(el) === false) {
	displayInline(el); // forces displaying the element
	console.log("Display value: ", el.style.display); // Display value: inline
}
```

## displayInlineBlock(arg)
Sets the CSS `display` property of `arg` to `"inline-block"`.
#### Parameters
`arg` (can be anything) — The element which you want to display, or its id. (will be checked using `elem(arg)`)
#### Return value
default value (`undefined`)
#### Example
Assuming there is an element with id `"myDiv"` which has the `style.display` value of `"block"`:
```javascript
var el = get("myDiv");
console.log("Display value: ", el.style.display); // Display value: block
displayInlineBlock(el);
console.log("Display value: ", el.style.display); // Display value: inline-block
```
This function is useful for manually setting the `style.display` property, if trying to restore it with `show(arg)` was unsuccessful.  
Assuming there is an element with id `"myDiv"` which has the `style.display` value of `"none"` and has not been hidden with `hide(arg)` before:
```javascript
var el = get("myDiv");
console.log("Display value: ", el.style.display); // Display value: none
if (show(el) === false) {
	displayInlineBlock(el); // forces displaying the element
	console.log("Display value: ", el.style.display); // Display value: inline-block
}
```

## visible(arg)
Sets the CSS `visibility` property of `arg` to `"visible"`. Mostly you would only need to set the `display` property, however if you need to change `visibility`, this is a short function which does that for you.
#### Parameters
`arg` (can be anything) — The element which you want to make visible, or its id. (will be checked using `elem(arg)`)
#### Return value
default value (`undefined`)
#### Example
Assuming there is an element with id `"myDiv"` which has the `style.visibility` value of `"hidden"`:
```javascript
var el = get("myDiv");
console.log("Visibility value: ", el.style.display); // Visibility value: hidden
visible(el);
console.log("Visibility value: ", el.style.display); // Visibility value: visible
```
Note that this function does not affect the CSS `display` property. If you make an element visible, it might still be invisible, because the `style.display` property may impact the element's visibility too.

## hidden(arg)
Sets the CSS `visibility` property of `arg` to `"hidden"`. Mostly you would only need to set the `display` property, however if you need to change `visibility`, this is a short function which does that for you.
#### Parameters
`arg` (can be anything) — The element which you want to make hidden, or its id. (will be checked using `elem(arg)`)
#### Return value
default value (`undefined`)
#### Example
Assuming there is an element with id `"myDiv"` which has the `style.visibility` value of `"visible"`:
```javascript
var el = get("myDiv");
console.log("Visibility value: ", el.style.display); // Visibility value: visible
hidden(el);
console.log("Visibility value: ", el.style.display); // Visibility value: hidden
```
Note that this function does not affect the CSS `display` property. If you make an element hidden, it would most likely become invisible, even if `style.display` is not `"none"`.

# Other functions

## addEvent(obj, event, fn)
Attaches an event handler to `obj`. Checks which method the browser supports, and rewrites itself so the check doesn't need to be done again.
#### Parameters
`obj` (object expected) — The object to attach the event handler to.  
`event` (string expected) — The name of the event to listen for.  
`fn` (function expected) — The function to run when the event occurs.
#### Return value
default value (`undefined`)
#### Example
Note: this function does not return anything specific, so be careful to pass the correct event and function.  
Assuming there is an element with id `"myDiv"`:
```javascript
function myFunction() {
	console.log("You clicked on my div!");
}
var el = get("myDiv");
addEvent(el, "click", myFunction); // remember that the event is "click", not "onclick"
```
Now every time the element is clicked on, the following text is logged to the console: `You clicked on my div!`.

## addScript(path, body)
Loads the script at `path` by adding a `<script>` tag to the document. The `<script>` tag is added at the end of `<head>` (if `body` evaluates to `false`) or at the end of `<body>` (if `body` evaluates to `true`).
#### Parameters
`path` (can be anything) — The path at which the script is located.  
`body` (can be anything) — A value specifying where to insert the script. (Optional, since nonexistent arguments are of type `"undefined"`, which evaluates to `false` — therefore the script would be added to `<head>` if the `body` argument is omitted.)
#### Return value
default value (`undefined`)
#### Example
Assuming there is a file called `myScript.js` located in the same directory as the HTML document:
```javascript
addScript("myScript.js");        // adds the script at the end of `<head>`
```
```javascript
addScript("myScript.js", false); // adds the script at the end of `<head>`
```
```javascript
addScript("myScript.js", true);  // adds the script at the end of `<body>`
```