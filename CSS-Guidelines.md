### Keep your code clean & clear

Strictly maintain proper indentation and spacing for the selectors and their rules.

One indentation = 1 tab/4 spaces, no more, no less.

Remove unwanted whitespaces and new lines.

### Avoid putting everything in a single line

Writing each selectors and each declarations in separate lines promotes readability and makes it easier to debug.

### Make efficient use of selectors

**Keep specificity to a minimum**

Specificity is the order of the CSS rules in which they will be applied.

A CSS selector with higher specificity overrides the one with lower specificity. Only the conflicting properties are overridden by the higher specific selector. If the selectors have equal specificity, the one which was declared at the last is the winner.

1. Ids selector has a specificity of 100
1. Classes, pseudo-classes, attributes selectors have a specificity of 10
1. Elements, pesudo-elements selectors have a specificity of 1
1. Universal selector(*) has a specificity of 0

` Rule	                               Specificity`
` p	                                  001`
` div p	                                  002`
` .name p	                          011`
` #content	                          100`
` body #content .name p.title a:hover	  133`
` body [id=content] .name p:first-line	  023`
` body #content p:not(.title)	          112`

Note:

:not() is a pseudo-class but it doesn't add any specificity on its own, but what is inside its parentheses does.

Inline styles override any order of specificity. Think of its value as 1000.

Inline styles can only be overridden by the use of !important. Think of its value as 10000.

**Avoid using #id**

Id has a specificity of 100, thus to override this selector, we are forced to use id again increasing the complexity and decreasing the performance. Id should be introduced only if absolutely necessary.

**Avoid using !important**

Using !important is always a bad idea for the very same reason as using Id. Try increasing specificity to achieve the same result by adding classes or element tags.

To override !important, we will need another !important with greater specificity. We should always try to remove the !important from our code.

### Use shorthand properties whenever possible

### Drop units when using a zero(0) value.

### Use vendor prefix for newer CSS3 properties

Adding vendor prefixes will support for a wide range of browsers and devices.

```css
.animate {
	-webkit-transition: all 2s linear;
	-moz-transition: all 2s linear;
	-ms-transition: all 2s linear;
	-o-transition: all 2s linear;
	transition: all 2s linear;
}
```

### Reuse styles and remove duplicate rules

Identify the generic styles which can be used in future also and make it a global style.

Decrease redundancy by merging selectors which have similar rules

Take advantage of frameworks such as Bootstrap which provides a boilerplate with a wide range of design templates, components, plugins, reset(normalize.css), etc. to ensure cross-browser compatibility and remove any inconsistencies. Using a grid system eliminate the need of new styles and helps to maintain consistency through the code. They are also helpful for the development of mobile-first and responsive design by the use of predefined classes.

### Reduce the number of image requests to the server

Use sprites - add smaller images/icons in a sprite

Remove duplicate image request. Make sure an individual image request is sent only once per page.