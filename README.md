# es6-server-lib-blueprint

> **Historical project — no longer maintained.** This repository is preserved as a reference to earlier work. It does not receive maintenance or security updates and is not recommended as a starting point for new projects.

> Blueprint for building an ES6 server library and publish it to NPM.

This was a starter template for writing an _NPM module_ with _ES6_, with `/src` and `/test` folders for functionality and unit tests. The original build and test instructions below are retained for historical reference.

## Folder Structure

#### /src

Write here your _ES6_ source files.

#### /test

Write here your _ES6_ unit tests.

#### /lib

This is the target folder for _ES5_ transpiled files. 

	(ES6)          (ES5)
	/src/foo.js -> /lib/foo.js

#### /coverage

This is the target folder for the test coverage report.

## Provided Scripts

There are a couple of _NPM scripts_ which make your developer life easier:

#### npm run build

It transpiles `/src` into _ES5_ compatible files in `/lib`.

#### npm run build:watch

It transpiles and monitor `/src` files for new changes.


#### npm lint

It checks your code for any possible problem or style errors accordingly to `.eslintrc`.

#### npm clean

It removes all the generated files in `/lib` and `/coverage`.

#### npm test

#### npm run test:watch

#### npm run test:cov

It runs the tests and produces a **test coverage report** in `/coverage`.



