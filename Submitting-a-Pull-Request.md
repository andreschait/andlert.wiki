**NOTE: 0.3.* is now in a separate 0.3 branch. The master branch is 0.4.**

## Requirements
* [Nodejs](http://nodejs.org/)
* [NPM](http://npmjs.org/)
* [Grunt ~0.4](https://github.com/gruntjs)

## First Time
In a terminal, inside the root of the andlert folder simply type `npm install`. This will install the dev dependencies to run the grunt tasks.

## Build
In a terminal, inside the root of the andlert folder simply type `grunt` ([More info on using grunt](http://gruntjs.com/)).

```
grunt
```

![Grunt](https://s29.postimg.org/4v21s87tz/screenshot.png)

This will lint and run unit tests on the src/andlert.js file before creating the lib/andlert.js and lib/andlert.min.js.

## Coding
All changes should be made to the source file `src/andlert.js`. The library files located inside the `lib/` folder are auto generated via the `grunt` build command.

**New functionality should include unit tests**.

## Pull Request Guidelines
* Create your feature branch off the `0.3` branch
* Develop in a topic branch (not master)
* Squash your commits
* Submit the PR to the ~~staging~~ `0.3` branch

***