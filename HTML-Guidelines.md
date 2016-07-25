### Use proper Doctype

Doctype is a must for every webpage. And it should be first thing in the page source above <html> and NOTHING should be above it, be any HTML markup, CSS rules, JS code or any comments. Otherwise, the browser will render the page in quirks mode and may cause some unexpected issues.

For HTML5, which is the current standard for web pages, use `<!DOCTYPE html>`

Additionally, every page should have `<html>, <head>, <body> & <title>` tags.

```html
<!-- This comment is appearing before doctype -->
<!DOCTYPE html>
<html>
	<head>
		<!-- Title is missing here -->
	</head>
	<body>
		<p>The <head> tag doesn't contain <title> element.</p>
	</body>`
</html>
```

```html
<!DOCTYPE html>
<html>
	<head>
		<title>Proper use of Doctype and HTML elements</title>
	</head>
	<body>
		<p>Doctype should be the first tag in any webpage.</p>
		<p>Always give a nice title for your page.</p>
	</body>
</html>
```

### Keep your code clean & clear

Strictly maintain proper indentation for nested elements. One indentation = 1 tab/4spaces, no more, no less.

Remove unwanted whitespaces/new lines.

### Add comments

Use of proper comments allows for better maintainability.

Use JSP comments to keep page source clear of the comments.

### Put CSS at the end of the `<head>` tag

Putting CSS styles and external stylesheets in `<head>` makes the page load faster.

### Put JS at the end of `<body>` tag

Putting the external scripts in the end ensures that page rendering is not blocked due to loading of a script.

### Make more use of semantic elements

Markup should be framed with semantic elements.

```html 
<ul>
	<li><a href="#">List item 1</a></li>
	<li><a href="#">List item 2</a></li>
	<li><a href="#">List item 3</a></li>
</ul>

<p>This is some text.</p>

<figure class="imageWrapper">
	<figcaption>Title for the image</figcaption>
	<img alt="random image" src="random.png">
</figure>
```

### Properly use element and attributes names

Always use lower case for element name and attributes.

Always use double quotes for attributes.

```html
<!-- Bad -->
<DIV>
	<P CLASS="label">Element & attributes names must be in lowercase.</P>
	<A href = '/link' class=btn>Use double quotes only as the standard</A>
</DIV>

<!-- Good -->
<div>
	<p class="label">Element & attributes names must be in lowercase.</p>
	<a href="/link" class="btn">Use double quotes only as the standard</a>
</div>
```

### Always Close Tags

Modern browsers closes any stray open tag. This is good if you forget end a tag there, but it will cause issues if that tag is prematurely closed moving the elements after that out of the wrapper. So, it is better to always close the tags.

Also, close the tags in the correct order.

### Attribute id MUST be unique in a page

Same Id can't be used more than once in a page. Pay close attention if the markup using id is being iterated over.

### Choose a meaningful name for id, class or any data attribute

Should use camelCase or not??

### `<img>` should always have a `alt` attribute

It will work as sort of a backup text when an image can not be loaded.

### Minimize the use of inline styles and scripts

Avoid the use of inline styles as it is difficult to override the style via CSS.

Avoid inline scripts to keep the markup free of any logic. Put the JS in script tag or better in external files.

### Validate the place of the elements in the markup

Never put a block element inside inline element

Only `li` should be the immediate child of `ul`

#### Keep nesting depth to a minimum

Don't overuse tags while nesting. A common example includes that of multiple nested divs, use of `span` inside `p` for a label, etc.

### **ALWAYS** run your code through W3C validator

Validating your code will give you a quick list of any of the violations as per the web standards.