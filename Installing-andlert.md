**0.4.* documentation, see [0.3.* documentation](https://github.com/andreschait/andlert/wiki/Submitting-a-Pull-Request)**

Andlert is developed using [RequireJS](http://requirejs.org/) and built using [Grunt](http://gruntjs.com/).

No dependencies are need to use andlert.js. They are removed during the built step.

## Prerequisites
The following should already be installed. Visit the sites below for install instruction if they aren't.

* [npm](https://npmjs.org/) ~v0.8.20
* [Node.js](http://nodejs.org/) ~v1.2.11

## Development Dependencies

Once the prerequisites are installed, installing the development dependencies is a breeze.

1. Fork andlert.js.
2. Clone the project in a working directory, USERNAME will be your GitHub username
```
git clone git@github.com:USERNAME/andlert.git
```
3. Checkout master  
```
git checkout master
```
4. Install development dependencies, this will install all required node modules into a `node_modules` folder  
```
npm install
```
5. Build the project to generate the library (JS and CSS files)  
```
grunt build
```
6. Once completed, you should be good to go. Try running `grunt test` (runs lint and tests) and `grunt build` (runs lint, tests, compiles SASS files into CSS, creates andlert.js and andlert.min.js files)

Source files are located in the `src` folder, and tests can be found in the `test` folder.