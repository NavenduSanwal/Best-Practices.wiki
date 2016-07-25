## A. Structure

### Keep your code clean & clear

Strictly maintaining proper indentation and spacing helps to organize the code in a more readable manner.

One indentation = 1 tab/4 spaces, no more, no less.

Remove unwanted whitespaces/new lines.

### Don't use short-cut with syntax

Don't omit the braces in if-else, while, for blocks.

Always end statements with a semi-colon.

Don't put semi-colon at unnecessary positions, like after if, for blocks.

### Follow proper naming conventions

Names should be meaningful and easily understandable by others.

Avoid using too long or too short names or abbreviations.

Always use camelCase for variables, identifiers, functions and objects and PascalCase for constructors.

Name for a jQuery object should start with '$'.

## B. Bad Practices and Better Design

### Avoid using global variables

Variables declared outside of a function are attached to the global scope. Additionally, variables used without decalring it first, i.e. without using var keyword, whether it is inside or outside any function makes it a global variable.

Global variables are extremely risky as they can used or modified by any part of the code or some other third party's code, either intentionally or un-intentionally.

Always declare the variables locally by using var keyword. Namespacing, closures, self-executing immediate functions are helpful in resolving clashing of variables and minimize global variables clutter.

### Proper use of var

Declare all of the variables at the starting of the functions and preferably assign some initial value. Hoisting?

Avoid re-declartions of the variables

Never declare variables inside a block

Single var vs multiple var statements

### Always use === instead of ==

Type checking

string - boolean - attention on number and string - null undefined

### eval() === evil()

Never use eval() as it execute the string raising some security issues.

**Never pass string in setTimeout or setInterval**

Passing string in setTimeout or setInterval works in the sense as eval(). Always pass function as the parameter.

### Optimize assignments

Use shorthand notation/short-circuit assignment for variable declaration and to have a default value.

Don't use the new operator for declaring the types (String, Boolean, Number, Object, Array, Function, RegExp)

Use ternary operator.

## C. Performance

### Areas for performance improvement

* Page Rendering
* Looping
* DOM manipulation
* Event binding/firing
* HTTP requests

### Looping

Avoid looping where it is not necessary

Avoid doing repetitive/heavy tasks that can be done outside the loop.

### DOM Caching

DOM manipulation is a heavy task and has a lot of performance impact. While selecting some DOM node which can be used later, make sure to Cache it. This will save time to re-select the DOM.Also, cache wisely.

Optimize the use of selectors. Start with id attribute if possible and then move your way down to class, tag and pseudo selectors.

Multiple id selector in a single query is useless. Also, query the id selector alone and chain other selectors .

### Event Binding

jQuery stacks event binding. Event will fire for each of the stacked event handler.

Event binding should not be done in a loop, function or callbacks. As each time the function will be called event binding will be stacked.

### HTTP requests

HTTP requests should be kept to a minimum as they have overhead of moving back and forth to server. This includes number of images, stylesheets, JS files and ajax calls.

Compressing and Concatenating CSS and JS files, use of sprites should be done.

Browsers also helps by caching these files.

### Reduce Redundant code

Modularize your code. Try to break a large function into multiple smaller functions.

Try to bundle similar set of instruction into a function which can be used on later wherever needed.

Take out similar code out of if-else block.

## Misc Common errors

### Truthy/Falsy Values:

Beware of the data type of variables you are doing operation on.

typeof always return a string, .val() returns a string, .is(':checked') return boolean ,. length

### Check for possible data issues.

Use parseInt or pasrseFloat while fetching numbers from DOM or ajax and some arithmatic operation is intended on these values.

 Use typeof to reduce error.

### window.load vs $(window).load()