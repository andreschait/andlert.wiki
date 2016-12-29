## Installing
Andlert can now be installed using [bower](http://twitter.github.com/bower/).
```
$ bower install andlert
```

### Straight into HTML

Include JS
```html
<!-- ideally at the bottom of the page -->
<!-- also works in the <head> -->
<script src="PATH_TO_FILE/andlert.min.js"></script>
```

Include CSS
```html
<!-- include the core styles -->
<link rel="stylesheet" href="PATH_TO_FILE/core.css" />
<!-- include a theme, can be included into the core instead of 2 separate files -->
<link rel="stylesheet" href="PATH_TO_FILE/default.css" />
```

### AMD (e.g requirejs)

```js
define(["PATH_TO_FILE/andlert.min"],function(andlert){
	//andlert is now available
});
```

## Usage

```js
andlert.log(message,type);
```
shorthand available to "success" and "error"
```js
andlert.success( message ); //same as andlert.log(message,"success");
andlert.error( message ); //same as andlert.log(message,"error");
```
extend method allows for custom methods
```js
andlert.custom = andlert.extend("custom");
andlert.custom( message ); //same as andlert.log(message,"custom");
```
```js
andlert.alert( message,function(){ 
	//after clicking OK
});
```
```js
andlert.confirm(message,function(e){
	if(e){
		//after clicking OK
	}else{
		//after clicking Cancel
	}
});
```
```js
andlert.prompt(message,function(e,str){
	if(e){
		//after clicking OK
		//str is the value from the textbox
	}else{
		//after clicking Cancel
	}
});
```
```js
andlert.alert(...).confirm(...)...
```