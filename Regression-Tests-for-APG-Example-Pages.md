The APG Regression Tests verify the example implementations of the WAI-ARIA Authoring Practice Guides design patterns and widgets found in this repository. They are not generalizable tests of the APG design patterns or widgets because they each test one out of many possible implementations of the design pattern or widget.

The example implementations can be found under the "Example" heading for each design pattern or widget. For example, in the [Checkbox](https://w3c.github.io/aria-practices/#checkbox) design pattern description under the "example" heading, there are links to two example implementations of the Checkbox pattern:
- [Simple Two-State Checkbox Example](https://w3c.github.io/aria-practices/examples/checkbox/checkbox-1/checkbox-1.html). 
- [Tri-State Checkbox Example](https://w3c.github.io/aria-practices/examples/checkbox/checkbox-2/checkbox-2.html). 

The regression tests verify the attributes and keyboard interactions as they are described on the example pages linked above. On each example page you will see tables with names similar to:
- "Keyboard Support"
- "Role, Property, State, and Tabindex Attributes".

Each row of these tables corresponds to a regression test. The table rows contain the attribute `data-test-id`, the value of which is referenced in the name of the corresponding regression test. If a test fails, it indicates a bug in the implementation of the example widget according to the description in these tables. Be sure to check, however, that the documentation does not contain any mistakes or bugs as well!

# Understanding regression test results

Test results in travis.ci are reported using the [TAP format](https://testanything.org/). The test names all have the format:

`<test file name> › <example file location> [data-test-id="<string>"]: <test description>`

For example, the test name for the test of the `space` key behavior for the [checkbox/checkbox-1/checkbox-1.html example](https://w3c.github.io/aria-practices/examples/checkbox/checkbox-1/checkbox-1.html) looks like:

`checkbox-1 › checkbox/checkbox-1/checkbox-1.html [data-test-id="key-space"]: key SPACE selects or unselects checkbox`

To read more about what this test is testing, look for the "space" row in the "Keyboard Support" table in [the example page](https://w3c.github.io/aria-practices/examples/checkbox/checkbox-1/checkbox-1.html).

# Running Regression Tests Locally

## Environment Set Up
1. Download Firefox (for compatibility with selenium webdriver, use version 55 or later)
2. Clone the APG git repository
3. In the root directory, run: `npm install`

## Running tests

To run all tests, run:

  `npm run regression`

To run a specific test, match on the name:

  `npm run regression -- --match *treeview-1a*`

# Writing Tests

## Framework

The test use the [Ava API](https://github.com/avajs/ava) for assertions.

The tests use [Selenium WebDriverJS API](https://seleniumhq.github.io/selenium/docs/api/javascript/index.html) to run tests in the browsers. Geckodriver is the technology that receives and acts upon instructions from Selenium.

## Test files

Each test file under `test/tests/` corresponds to a single example page. Each test file contains multiple tests wrapped in an `ariaTest` calls. The `body` argument of the ariaTest is a declarative test of a behavior described in the example.

### ariaTest

The ariaTest API:

```
 const ariaTest = function (desc, page, testId, body, skip)

 Declare a test for a behavior documented on and demonstrated by an
 aria-practices examples page.

 @param {String} desc - short description of the test
 @param {String} page - path to the example file
 @param {String} testId - unique identifier for the documented behavior
                          within the demonstration page. See 
                          attribute `data-test-id`.
 @param {Function} body - script which implements the test
 @param {string} skip - if present, skip the running the test.

```

**page**

The path to the example page after `example/`. `ariaTest` will build the location of this file, assign it to `t.context.url`, and load it into the browser session.

**testId**

In the example page, each `tr` element in the "Keyboard Support" and "Role, Property, State, and Tabindex Attributes" tables should have `data-test-id` corresponding to this `testId` value. The test will error if the `data-test-id` cannot be found. The rows with that `data-test-id` contains the documentation for the test contained in the `ariaTest` function.

There can be one or more `ariaTest` function calls that refer to a single `data-test-id` in a single file. 

**body**

The body function MUST accept one argument: `t`. `t` is the Ava execution object that contains the Ava Test API. It also contains the selenium session for this tests file under `t.context.session`, which is an object of class WebDriver ([see WebDriver Class documentation](https://seleniumhq.github.io/selenium/docs/api/javascript/module/selenium-webdriver/index_exports_WebDriver.html)).

### Writing declarative tests

* All `ariaTest` test bodies should begin with `t.plan(n)` where `n` is the number of assertions in the tests. Although tedious to count when writing the test, this "plan" will help prevent false positives in your tests and help you to be confident that every assertion you wrote was executed and passes. Read about [ava assertion planning here](https://github.com/avajs/ava#assertion-planning).
* Test should be well commented. The order of interactions with the browser should be clear while reading the test in case a test fails and a contributor needs to reproduce the error.
* All ava assertions should included clear error messages that can double as documentation of the test.
* All tests are asynchronous. You might need to use the selenium wait (`t.context.session.wait`) wrapper to wait on a dom change before making an assertion, as an assertion may be made faster than the dom will update. Read more about [asynchronous browser testing here](https://bocoup.com/blog/a-day-at-the-races).

### Skipping known failures

`ariaTest.skip`

If the test fails due to a known bug in the example, call `ariaTests.skip`. This uses the native ava test skipping and reporting, which you can read about [here](https://github.com/avajs/ava#skipping-tests). When you add "skip" to test include a comment referencing the issue that documents the bug.

### Test page global constants

`exampleFile`

This constant refers to the example page that will be tested by this test file.

`ex`

All html selectors and example page specific structure should be contained in the `ex` global object declared at the top of the page. This should ease the work of future maintainers. If the html structure in an example page changes, it should be easy to update the tests by primarily updating the `ex` global object.

*other global helper functions*

Functions that will ease the tests of this particular example page. These functions assume the HTML structure of the specific page and may need to be updated if the example HTML is changed.

### Imports

Tests all rely on the following imports:

```
const { ariaTest } = require('..');
const { By, Key } = require('selenium-webdriver');
```

As well as any number of helper functions from the test/util directory.

### test/util/ assertions

All utility functions count as one assert for `t.plan()` calculations. See the file under `test/util` for further documentation

 * assertAriaActivedescendant (t, ariaDescendantSelector, optionsSelector, index)
 * assertAriaControls (t elementSelector)
 * assertAriaDescribedby (t elementSelector)
 * assertAriaLabelExists (t, elementSelector)
 * assertAriaLabelledby (t elementSelector)
 * assertAriaRoles (t, exampleId, role, roleCount, elementTag)
 * assertAriaSelectedAndActivedescendant (t, ariaDescendantSelector, optionsSelector, index)
 * assertTabOrder (t, tabOrderSelectors)
 * assertRovingTabindex (t, elementsSelector, key)
 * assertAttributeDNE (t, selector, attribute)
 * assertAttributeValues (t, elementSelector, attribute, value)

### Writing test/util/ assertions

* Assertion util functions should include only one call to `t.pass()` in order for the call to count as one assertion in the calculation of `t.plan()`.
* Use the native node `assert` library for multiple assertions. All requirements under the section "Declarative test norms (ariaTest)" apply here as well.