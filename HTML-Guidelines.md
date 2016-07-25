## Use proper Doctype

Doctype is a must for every webpage. And it should be first thing in the page source above <html> and NOTHING should be above it, be any HTML markup, CSS rules, JS code or any comments. Otherwise, the browser will render the page in quirks mode and may cause some unexpected issues.

For HTML5, which is the current standard for web pages, use `<!DOCTYPE html>`

Additionally, every page should have `<html>, <head>, <body> & <title>` tags.

## Keep your code clean & clear

Strictly maintain proper indentation for nested elements. One indentation = 1 tab/4spaces, no more, no less.

Remove unwanted whitespaces/new lines.

## Add comments

Use of proper comments allows for better maintainability.

Use JSP comments to keep page source clear of the comments.

## Put CSS at the end of the <head> tag

Putting CSS styles and external stylesheets in `<head>` makes the page load faster.