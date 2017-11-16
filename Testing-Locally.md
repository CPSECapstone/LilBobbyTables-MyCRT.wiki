Tests are implemented with [mocha](https://mochajs.org) and [chai](http://chaijs.com) in typescript. Each module's tests are held in that module's `src/test` folder and have the file extension `.test.ts`

# Running Tests

Tests for individual modules are run with grunt from within the scripts directory. The normal build pipeline does not compile .test.ts files, and these must be specifically compiled when running tests. For each module, 

- tests are compiled with `grunt build-MODULE-test`
- tests are run with `grunt test-MODULE`

For example: 
```
grunt build-common-test
grunt test-common
```

To build and run all tests for all modules, run `grunt build_and_test`

For more information, check the [Grunt Testing Tasks](https://github.com/CPSECapstone/LilBobbyTables-MyCRT/wiki/Grunt-Tasks#testing)

There is not currently a way to "watch" typescript files as is done when developing, so each time the test code is changed, it needs to be re-compiled before the tests are run.
