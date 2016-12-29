**0.4.* documentation, see [0.3.* documentation](https://github.com/andreschait/andlert/wiki/How-to-Use)**

This guide will show you how to include and start using alertify.js in your projects. If you're a developer looking to extend and/or customize andlert.js, see [installing andlert.js](https://github.com/andreschait/andlert/wiki/Installing-andlert.js) 

## Including andlert.js in your project

### Using bower
Andlert.js can be installed using [bower](http://twitter.github.com/bower/).
```
$ bower install andlert
```

### Inserting into HTML

Include JS
```html
<!-- ideally at the bottom of the page -->
<!-- also works in the <head> -->
<script src="PATH_TO_FILE/andlert.min.js"></script>
```

Include CSS
```html
<!-- include the core styles -->
<link rel="stylesheet" href="PATH_TO_FILE/andlert.css" />
<!-- include a theme, can be included into the core instead of 2 separate files -->
<link rel="stylesheet" href="PATH_TO_FILE/default.css" />
```