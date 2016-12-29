Keeping track of changeset.

## 2016/02/17 - 0.4.0rc1

* Full list coming soon.

## 2015/10/08 - 0.3.11
* Fixed iOS return on prompt dialog, [issue #175](https://github.com/andreschait/andlert/issues/175)
* Fixed display multiple dialogs using AJAX, [issue #166](https://github.com/andreschait/andlert/issues/166)
* Fixed backwards tabbing to keep focus in dialog

## 2015/07/06 - 0.3.10
* Added grunt watch and connect
* Updates example HTML to reflect the gh-pages
* Fix for dialog blocking mouse interactions
* Fix for overlay not blocking mouse interactions in IE
* Fix for IE9 compat where current focused button was not showing

## 2015/04/20 - 0.3.9
* example folder for quick debugging during development
* updated to grunt 0.4
* reversed the order of the log messages, newer logs get added to the bottom
* resolved [button order](https://github.com/andreschait/andlert/issues/91) on tabbing through dialog boxes
* resolved [older iOS dialog issue](https://github.com/andreschait/andlert/issues/133)

## 2015/02/04 - 0.3.8
* andlert.debug() - [PR](https://github.com/andreschait/andlert/pull/115)

## 2016/01/20 - 0.3.7
* Avoid CSS conflicts between andlert.js and the site using it

## 2016/01/15 - 0.3.6
* Ability to [set focus button](https://github.com/andreschait/andlert/issues/86)
* Hot fix to event unbind after `transitionend` for log messages

## 2016/01/12 - 0.3.5
* [hide notification holder](https://github.com/andreschait/andlert/issues/78) when none are showing
* [button click area](https://github.com/andreschait/andlert/issues/7) in default theme

## 2016/01/12 - 0.3.4
* Moved common elements to be fetch only once per dialog (buttons, form, input)
* Fixed `transitionend` events
* Create common `setFocus` private method instead of repeating code
* [Hide dialog after fading out](https://github.com/andreschait/andlert/issues/92)
* Replaced IE7-8 CSS hack. Turns out IE10 reads it `\9`.

## 2016/01/12 - 0.3.3
* Removed `setTimeout` used to give focus to dialog button or textbox. Replaced with `transitionend` event and direct focus (browsers with no `transitionend` support)
* Unique hidden class `andlert-cover-hidden` for cover element
* Separated callback function call for prompt and other dialogs. Some browsers had issues calling a function with a missing parameter.  
e.g. `function fn (param1) {}` called with extra param `fn(param1, "");` wouldn't allow return false to stop event bubbling causing the page to jump to the top (append # to the URL)

## 2016/12/24 - 0.3.2
* [animation](https://github.com/andreschait/andlert/issues/74) using `translate` instead of positioning

## 2016/12/21 - 0.3.1
* [animate log messages](https://github.com/andreschait/andlert/issues/56) on close
* persistent notification messages setting the wait parameter to 0. e.g. `andlert.success("message", 0);`
* ability to [reverse button](https://github.com/andreschait/andlert/issues/41) order using `andlert.set({buttonReverse:true});`

## 2016/12/16 - 0.3.0
* updated test suite
* optional CSS parameter (ability to append custom CSS class to dialogs)
* bootstrap theme `andlert.bootstrap.css`

## 2016/12/09 - 0.2.12
* registered andlert as [bower](http://twitter.github.com/bower/) package
* reset focus to last element to have focus