_Transcribed from the storyboard project._

An important part of our project is going to be to create tests for all of the functions we make. (In fact, we need to make tests ***first*** before developing the features themselves, and be sure to consistently run all of our tests...this is key to Agile development!) In our case, we can attach our tests to our CI checks so that our code is always being checked against expected behavior. To do this, I've added [**jest**](https://jestjs.io/ "Jest homepage") to our package set. Jest is a JS testing framework that lets us easily make tests for our functions and run them in our CI checks.

# File Name: `*.test.js`

Inside of our base project folder, you can see `basicTest.test.js`. ***Any file*** *that follows the format `*.test.js` is a test file that jest will find and run as part of the testing process.* As far as I know, it doesn't matter where the file is in our project: if it follows `*.test.js`, it is a jest test file. (This fact is actually helpful for us...this means that we can place test files throughout our project folders so we can easily access the files inside, and jest will still be able to find the tests.)

# Basic Tests

Looking back at `basicTest.test.js`, you can see a single basic test case inside. For each test we want to make, we call the function `test([test name], [test function])`, which takes in two parameters.

- The `test name` is simply a string that describes what the test does. In this case, we're just adding some numbers together.
- The `test function` is what the test actually does in the code. In this file, we've made use of an [arrow function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions 'Arrow Function Documentation') to define what our test should do.

Most of the action of the test occurs in the `test function`. So when we say we're "writing tests", we're really referring to writing out these functions. 

# Test Functions

From my research, Jest tends to be really nice in terms of syntax and readability. In this test, we told jest to ***expect*** **1 + 2** ***to be*** **3.** So, we used the `expect(value).toBe(value)` syntax. If the two values are the same, the test passes! Otherwise, it fails. (Test passes/failures then bubble up as part of the jest process, and can determine whether the CI check passes or fails.)

## Matchers

In the last example, we compared two values using `toBe()`. (Technically, `expect()` returns something called an *expectation* object, which we then call a *matcher* on, like `toBe()`, in order to resolve the test into a pass or failure.)

*Javascript is a tricky language, and `toBe()` will not always work!*

`toBe()` uses [`Object.is()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/is 'Object.is() Documentation'), which does an alright job at comparing values, but isn't perfect. To compare Objects and Arrays, you need to use `toEqual()`, which moves through an entire object or array structure and compares its values one-by-one to the expected. If you're testing a function that should return a certain object or array, you should use this matcher.

Alongside these, jest has a bunch of other matchers that could be useful when we're writing our tests. You can see a list of some of them [here.](https://jestjs.io/docs/using-matchers 'Matchers Tutorial')

## Testing for Errors

What if we want to check that our code throws a certain error if our function goes wrong? Jest gives us a way to do this! Take a look at the following example: 

```javascript
test('badFunction() should throw "badFunction Error!"', () => {
  expect.assertions(1);
  try {
    badFunction();
  } catch (e) {
    expect(e).toMatch('badFunction Error!');
  }
});
```

We use a `try/catch` block in order to catch the error from `badFunction()`. Then, we `expect()` the error `toMatch()` what we're looking for. (Take a look at the [matchers documentation](https://jestjs.io/docs/expect#tomatchregexp--string 'toMatch() Info') for more information on this.) Most importantly, we include `expect.assertions(1)` at the top of the method. This line means that the test expects to move through one assertion (i.e. the `expect(e)` line) during its runtime. If it doesn't reach that line, then the test will be marked a failure. This is important because if `badFunction()` *doesn't throw* (which is unintended behavior!), we will never reach the `catch` section of our code and never fire our assertion. The test will be marked a pass even though our `badFunction()` isn't working correctly!

## Asynchronous Code

*Before reading on, I would suggest taking a look at our wiki page on [async/await.](https://github.com/Jordan883/storyboard/wiki/Async-Await 'Async Await')*

A lot of our code in this project is going to be asynchronous, so we'll need to account for that when we write our tests. For instance, imagine that we have an asynchronous function `takesAWhile()`, which has no inputs and returns the value 2. The easiest way to write a test for an async function would be to do this:

```javascript
test('Should return 2', async () => {
    const value = await takesAWhile();
    expect(value).toBe(2);
});
```

Here, we `await takesAWhile()` and store its output (2) inside of `value`. Then, we call the exact same expectation-matcher syntax as before. ***(Also notice that we've marked our test function as `async`...this is because we used another async function inside!)***

Jest has a bunch of other possible async syntax for Promises and Callbacks, but I don't expect we'll need to use any for our project. You can take a look at these methods [here.](https://jestjs.io/docs/asynchronous 'Jest Async Tutorial')

# Setup/Teardown

For a good number of our tests, I expect that we would need some setup beforehand. For instance, if we want to test a function to get a user from the database, we would need a user to exist in the database first. Jest gives us deep controls on exactly what we would like to do before and after each test executes.

This control process is mainly facilitated by four basic functions:

- `beforeEach([setup function])` means that jest will do the `[setup function]` at the start of each test on the file.
- `afterEach([teardown function])` means that jest will do the `[teardown function]` at the end of each test on the file.
- `beforeAll([setup function])` means that jest will do the `[setup function]` once before running any tests on the file.
- `afterAll([teardown function])` means that jest will do the `[teardown function]` once after running all tests on the file.

So, to do setup/teardown, you would fill out any of these functions that you would like to have done, and then place them at the start of your test file, before any of your tests.

Usually, for each of these, you would declare the input `[function]` to be an [arrow function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions 'Arrow Function Documentation') and put whatever you want to do inside the arrow function's body. (See the test in `basicTest.test.js` for an example of this.) 

*One more note: I expect that a lot of our setup/teardown will involve working with the database. Be sure to watch out for async/await syntax when you call these methods!*

## Setup Execution Order

From my understanding, you can basically consider setup execution order to be:

```javascript
beforeAll();
for (let test of tests) {
    beforeEach();
    test();
    afterEach();
}
afterAll();
```

## `describe()`

Each of the four functions above will apply for all of the tests inside of their file. However, if we want to have special setup or teardown for only a *few* tests in the file, we can use `describe([description], [tests function])` to do it. `describe()` takes in two inputs:

- `description` is a string describing the set of tests that this `describe()` applies to. For example, if we want to have special setup for all of our tests that involve deleting users from the database, we could input 'tests for deleting users'. You can think of this in the same way as the `test name` from the `test()` function.
- `tests function` is a function that contains all of the tests and the setup that we want to do in this `describe()` call. Like some other functions on this page, it's helpful to simply input an [arrow function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions 'Arrow Function Documentation') here, then fill the body with what you want to do. In this case, you'd fill the body with any of the four setup functions that you'd like, and then list all of the test() calls that you want those setup functions to apply to.

In short, you can think of `describe()` like defining a set of tests within a set of tests. Each `describe()` block has a name (i.e. `description`), and inside of it, it has its own special setup/teardown methods that it will apply to the set of tests that it contains.

## `describe()` and Execution Order

In my last paragraph, I described the `describe()` function as being like a *block.* This is also true for the execution order! You can think of a describe() call as being like an internal block in the code. Here's an example from [jest's guide](https://jestjs.io/docs/setup-teardown "Jest Setup/Teardown Tutorial"): 

```javascript
beforeAll(() => console.log('1 - beforeAll'));
afterAll(() => console.log('1 - afterAll'));
beforeEach(() => console.log('1 - beforeEach'));
afterEach(() => console.log('1 - afterEach'));

test('', () => console.log('1 - test'));

describe('Scoped / Nested block', () => {
    beforeAll(() => console.log('2 - beforeAll'));
    afterAll(() => console.log('2 - afterAll'));
    beforeEach(() => console.log('2 - beforeEach'));
    afterEach(() => console.log('2 - afterEach'));

    test('', () => console.log('2 - test'));
});

// OUTPUT:
// 1 - beforeAll
// 1 - beforeEach
// 1 - test
// 1 - afterEach
// 2 - beforeAll
// 1 - beforeEach
// 2 - beforeEach
// 2 - test
// 2 - afterEach
// 1 - afterEach
// 2 - afterAll
// 1 - afterAll
```

The first (i.e. outer) `beforeAll()` and `beforeEach()` trigger first, and then the first test happens. Then, the first `afterEach()` triggers because the first test is done. 

Then, the describe block triggers. The second (i.e. inner) `beforeAll()` triggers first. Then, with the describe block being *internal* to the outer code, the *first* `beforeEach()` triggers next, *followed by the second* `beforeEach()`. The second test runs, and we work out backward: the *second* `afterEach()` goes off, then the first `afterEach()`. 

(Here's one way to think about this: you have to go through the outside layer before you can get through the inside layer. Then, to leave, you have to go through the inside layer first, then the outside layer. This same execution pattern happens with all of the `...Each()` functions that just triggered.)

Now, all of the `...Each()` calls are done, and the `describe()` block is done. So we call our second (internal) `afterAll()`, and the first `afterAll()` goes last. (Same as before, we have to go internal -> external to leave, so the second goes before the first.)

## A Warning About Execution Order

***In general, when writing test files, you'll want to keep all of your executable steps within either `test()` functions or setup/teardown functions.*** You can use `describe()` to group tests and setup together as I described earlier. But, for any of your executable test steps or setup steps, keep them inside of the `test()` or setup functions. Otherwise, [execution order can get a bit weird.](https://jestjs.io/docs/setup-teardown#order-of-execution "Jest Setup/Teardown Tutorial, Execution Order")

# Mocking

I expect that mocking will be *super helpful* for us during testing. What mocking means is setting up a *fake function* for testing purposes. In other words, instead of relying on a heavy, fully-implemented, real function for testing, we can use a "dummy function" that's super-lightweight, lets us record inputs, and sends set outputs. (In fact, mocking in jest has a lot of cool features that are helpful for testing!)

For example, lets say we want to do some testing on some of the functions in our [`routes`](https://github.com/Jordan883/storyboard/wiki/Directories:-routes "Routes Wiki Page"). Quick summary: functions in `routes` will take in requests, then call functions from `data` to interact with the database, then send back a response. In other words, each of our `routes` functions will make use of functions from `data`. Another thing to note: database functions are generally heavy operations that take a (relatively) long time to do! Plus, we're going to be writing our specific database functions ourselves, so we can't guarantee if those functions are working correctly on their own. Another way to put it: in order to test our `routes` functions, we would have to rely on our `data` functions, which we aren't sure as to whether they're working correctly. More importantly, whoever is working on and testing `routes` would have to wait for `data` work to be done, and this is a painful blocker for our development.

Mocking to the rescue! Instead of calling the actual `data` functions, a `routes` test can create *mocks* of the `data` functions it needs. These mocks can check for expected inputs and return expected outputs as desired by the tester. This has some major benefits:

- Mocking functions are a lot more lightweight than using the real ones.
- You don't have to wait for `data` development to be done before you make `routes` tests
- By using mocks, we can create functions that are *always correct* for sake of the test. So, if the `routes` test fails with a mock, we know for *certain* that something inside our `routes` function is wrong. (If we were to use the real `data` function, and something inside *that* function was wrong, it would also cause the `routes` test to fail, and we wouldn't be sure if there was a bug in `data` or `routes`!)

In other words, mocks should be core to our testing process, especially in order to make well-modularized unit tests.

*(However, we would still want to make versions of the `routes` tests that use the ***real*** `data` functions! These would be ***integration tests*** which cover a greater spine of our site's functionality. Of course, they have the drawbacks described earlier, but they're still important for sake of testing that each of our site's components comes together correctly.)*

## Basic Mocking in Jest

Using `jest.fn([function])` creates a mock. `function` is a function that describes is whatever we want our mock to do. (Again, [arrow functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions "Arrow Function Documentation") are your friend.) In testing, you'll want your `function` to be something really simple that does something you'd expect the real function to do. (Hence, "mocking" the function.) For instance, if a real `data` function queries the database to get user data, a mock would likely just be:

```javascript
const getUserMock = jest.fn(() => {
    const getUserMockOutput = {
        type: 'child',
        email: 'myemail@google.com',
        name: 'Test User',
        username: 'TestUser123',
        password: 'myPassword123!',
        content_restrict: [3.0, 3.0]
    };
    return getUserMockOutput;
});
```

Instead of going to the actual database to get a user, we just create an on-the-spot object that acts as a valid user and return it. In this way, `getUserMock` is able to recreate the function to get a user without actually doing it. This is lighter-weight than actually queuing the database to give us a user, and we know that the user that the mock gives us will always be correct, so we can use it in our `routes` tests without fear of it being wrong.

**(Note: This example actually isn't a very good mock! There's a better way to declare mocks like this as described [below.](https://github.com/Jordan883/storyboard/wiki/Testing-in-JS:-Jest#mocks-and-output "Mocks and Output"))**

## `.mock`

The cool part of using jest's mocks is the `.mock` property. When you make a mock function, like `getUserMock` above, you can look at its `.mock` property (`getUserMock.mock`) to see data about the mock. For instance:

- `.mock` can tell you how many times this mock function has been called.
- `.mock` can tell you what inputs this mock has received.
- `.mock` can tell you what this mock has output.
- And more! Check out jest's [mock tutorial](https://jestjs.io/docs/mock-functions "Jest Mock Tutorial") for more information.

## Mocking to an Object

Mocks have a function `.bind` that attaches a mock function to an object, like so: 

```javascript
const myMock2 = jest.fn();
const b = {};
const bound = myMock2.bind(b);
bound();
```

This example creates a mock, attaches it to empty object `b`, then calls it as `bound()`, which effectively calls `b.myMock2()`. In this way, in the same way as object methods, you can attach a mock to an object and call it accordingly. (Note that jest.fn() doesn't have an input function here. This just means that myMock2 exists as a jest mock, but does nothing. In fact, this is how you'll *usually* start a mock, as described below.)

## Mocks and Output

Earlier, I showed an example mock that returns an object. There's a better way to implement this kind of mock, however. Calling `mockReturnValueOnce` and `mockReturnValue` on a mock, in order, is a shorthand way to tell a mock exactly what it should output. For example, let's say we're using a mock in a test that we want to output a value of 2 first, then a value of 3, and then output 0 for all future calls. To put this together, we can say:

```javascript
const myMock = jest.fn();
myMock.mockReturnValueOnce(2).mockReturnValueOnce(3).mockReturnValue(0);

// Now we'll see the output on these. 
console.log(myMock(), myMock(), myMock(), myMock());
// > 2, 3, 0, 0
```

This way, we can directly tell a mock what we want it to output. Even better, this method isn't hard-coded like the first mock example above! This means that this mock is less likely to contain an error, and can output different things over the course of the test, whatever we want it to output. (In fact, you don't have to use the same data types either! I chose 2, 3, and 0 for this example, but you can tell it to output 2, then 'x', then `true` for all future calls using the exact same technique.)

## Mocking a Module

This is another use case for jest mocks that I expect to be ***very*** powerful for our project! Jest can actually take on the role of mocking *entire modules* worth of functionality. Using this technique, we very well *can* make independent `routes` unit tests while mocking any `data` functions that we need!

To start with a simpler example, let's take a look at what a possible test with the the user `data` module could look like: 

```javascript
const userData = require('users.js'); // From data folder

jest.mock('userData');

test('should get all users', async () => {
    const output = [{
        type: 'child',
        email: 'myemail@google.com',
        name: 'Test User',
        username: 'TestUser123',
        password: 'myPassword123!',
        content_restrict: [3.0, 3.0]
    }];
    userData.getAllUsers.mockResolvedValue(output);

    const users = await userData.getAllUsers();
    expect(users).toEqual(resp);
});
```

First, we import our `users.js` file from the `data` directory, which contains our database functions for users. We store our import in a const variable, `userData`. Then, we tell jest to mock the functionality of this entire module! 

Now that `userData` is being mocked, we can start defining its simple behavior in the test. We directly create an output that we want our mock to spit out, and then tell the mock that it should release that output when we call `userData.getAllUsers()`. 

Then, we execute the test as normal. We await the result from `userData.getAllUsers()` (which is now mocked!) and compare it to an expected result. *(Recall that we need to use `.toEqual()` to compare objects. Also, we need to use `await` because `getAllUsers()` is an async function, ***and*** we need to mark our entire input test function (the arrow function) as `async`.)*

### Side Note: A More Exciting Case

***Ultimately, this is not a very exciting test case.*** All we did was tell jest to mock a function, give it an output to spit out, and compare that output against itself (i.e. our earlier definition, `output`, in the test function). This example was a good way to show the functionality of mocking a module, but it ultimately does nothing of value. 

A case that would be more useful (but also more difficult!) would be to use mocking to test `routes`. To do this, we would likely need to do the following:

- Import the following modules:
    - `users.js` from the `data` directory; contains DB functions
    - `users.js` from the `routes` directory; contains routing functions
    - `axios`, an npm module that can make API calls. (We haven't discussed/installed this module yet!)
- Using jest, *mock* the `data/users.js` functions.
- Using a `beforeAll()` call, start our web server. (This means that our app code is running and can accept API calls!)
- Inside of our tests...
    - With our mock of `data/users.js`, define the outputs that each of our mocked database functions should spit out.
        - (These data functions will be called internally by our `routes/users.js` functions, which is what we're trying to test here!)
    - Use `axios` to make API calls to our routing functions. These calls should follow the following execution:
        - **`axios` call -> routing function -> data function ***(mocked!)*** -> routing function -> output**
    - So, in total, we use `axios` to call our routes, which calls our mocked data functions, and the mocked output is passed all the way back up through the routing function and out to us as a response. Then, we can use standard jest matching (`expect()`, `toBe()`, etc.) to verify that our output is correct.

By putting all this together, we can ensure that our routing functions work correctly without depending on the data module for testing. In other words, this model would be our *unit tests* for our routing!

## Naming Mocks

When writing tests, it can be helpful to name the mocks we make, so that if the tests fail and spit out an error, we know which mock (if any) may be related to it. To name a mock, simply call `.mockName([string])` on a mock function. For instance:

```javascript
const myMock = jest.fn();
myMock.mockName('myMockName');
```

This means that, if an error message is printed related to `myMock`, it will be referred to in the error message as 'myMockName'.

## Mocking and Matchers

Lastly, mocking contains some useful [matchers](https://jestjs.io/docs/mock-functions#custom-matchers "Jest Mocking Matchers") that can be called as conditions on test cases. The link here gives a primer on some of them.

## More Complex Stuff: Partial Mocks and Implementation Controls

The [jest tutorial](https://jestjs.io/docs/mock-functions#mocking-partials "Jest Partial Mocking Tutorial") for mocking includes additional details on things like creating partial mocks and having deeper control on mock implementations. These are some more complex topics that I don't suspect we'll immediately need, but I'm leaving the link here in case we have to cross this bridge later.