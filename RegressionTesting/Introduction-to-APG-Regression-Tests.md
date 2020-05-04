# Example Pages

## What are we testing?

The regression tests test the behavior of example implementations of an WAI-ARIA Design Pattern or Widget.

1. See the [slider](https://w3c.github.io/aria-practices/#slider) design pattern. It contains two examples:
    * [Horizontal Slider Example](https://w3c.github.io/aria-practices/examples/slider/slider-1.html).
    * [Slider Examples with aria-orientation and aria-valuetext](https://w3c.github.io/aria-practices/examples/slider/slider-2.html)
3. The regression tests test the behavior and structure of the widget under the ["Example"](https://w3c.github.io/aria-practices/examples/slider/slider-1.html#ex_label) heading.
4. Each regression test of the widget is mapped to a row in the following tables:
    * [Keyboard Support](https://w3c.github.io/aria-practices/examples/slider/slider-1.html#kbd_label)
    * [Role, Property, State, and Tabindex Attributes](https://w3c.github.io/aria-practices/examples/slider/slider-1.html#rps_label)

## `data-test-id`

1. Each row has a "data-test-id" to match the test to the row. The row serves as documentation for the test, it describes what the test is testing.
    * `data-test-id` naming convention is not strict.
        * Attribute table: `<element or role type>-<attribute>-<attribute-value>`.
        * Keyboard table: `<table header>-<key>`.
    * Two rows can use the same `data-test-id` if it makes sense to test both rows in a single test.
        * Example: the `tabindex='0'` and `tabindex='-1'` rows in the radio [group example](https://w3c.github.io/aria-practices/examples/radio/radio-1/radio-1.html) both have `data-test-id="radio-tabindex"`.
    * One row might have multiple tests.
         * The "Space Enter" row in [Menubar Keyboard Support table](https://w3c.github.io/aria-practices/examples/menubar/menubar-1/menubar-1.html#kbd1_label) and the "Space Enter" in the [Submenu Keyooard Support table](https://w3c.github.io/aria-practices/examples/menubar/menubar-1/menubar-1.html#kbd1_label) both have two tests each, one for each key.

# Tests

## Location

* All tests are located under:
    * [test/tests](https://github.com/w3c/aria-practices/tree/master/test/tests)
* All helper functions are located under:
    * [test/utils](https://github.com/w3c/aria-practices/tree/master/test/utils)

## Test Names and Output

Read about test names and output in [existing documentation](https://github.com/w3c/aria-practices/wiki/Regression-Tests-for-APG-Example-Pages#understanding-regression-test-results)

Default Ava format:
```
  ✔ slider/slider-1.html [data-test-id="slider-role"]: role="slider" on div element (600ms)
  ✔ slider/slider-1.html [data-test-id="tabindex"]: "tabindex" set to "0" on sliders (124ms)
  ✔ slider/slider-1.html [data-test-id="aria-valuemax"]: "aria-valuemax" set to "255" on sliders (135ms)
...
  ✔ slider/slider-1.html [data-test-id="key-right-arrow"]: Right arrow increases slider value by 1 (4.1s)
...
  14 tests passed
```

TAP format (specify with `-t`):
```
TAP version 13
# slider/slider-1.html [data-test-id="slider-role"]: role="slider" on div element
ok 1 - slider/slider-1.html [data-test-id="slider-role"]: role="slider" on div element
# slider/slider-1.html [data-test-id="tabindex"]: "tabindex" set to "0" on sliders
ok 2 - slider/slider-1.html [data-test-id="tabindex"]: "tabindex" set to "0" on sliders
# slider/slider-1.html [data-test-id="aria-valuemax"]: "aria-valuemax" set to "255" on sliders
...
# slider/slider-1.html [data-test-id="key-right-arrow"]: Right arrow increases slider value by 1
ok 7 - slider/slider-1.html [data-test-id="key-right-arrow"]: Right arrow increases slider value by 1
...
1..14
# tests 14
# pass 14
# fail 0
```

## How to declare "a test"?

### `ariaTest`

```javascript
ariaTest(
  'Right arrow increases slider value by 1',         // Short description
  'slider/slider-1.html',                            // Example file
  'key-right-arrow',                                 // data-test-id
  async (t) => {                                     // Declarative test

    t.plan(1);                                       // https://github.com/avajs/ava#assertion-planning

    const sliders = await t.context.session.findElements(By.css(ex.sliderSelector));

    // Send 1 key to red slider
    const redSlider = sliders[0];
    await redSlider.sendKeys(Key.ARROW_RIGHT);

    t.is(
      await redSlider.getAttribute('aria-valuenow'),
      '1',
      'After sending 1 arrow right key to the red slider, the value of the red slider should be 1'
    );
  }
);
```

* Each test is declared in an async function passed to our `ariaTest` API.
* The other arguments to ariaTest make up the name of the test.
* Each test file contains a series of ariaTest calls which will be executed in order.
* ariaTest is our wrapper around the [Ava test framework](https://github.com/avajs/ava).
    * Ava is an vetted and robust open source project for running tests.
    * Provides [assertion API](https://github.com/avajs/ava#assertions) which we access via the argument `t`.
    * Provides test planning: `t.plan(1)`
    * Ava documentation is very good!
* Before the declarative test is executed, `ariaTest`:
    * Loads the example page
        * url can be reference by `t.context.url`
    * Verifies the documentation exists by searching for the `data-test-id`
* More on ariaTest
    * [Documentation on `ariaTest`](https://github.com/w3c/aria-practices/wiki/Regression-Tests-for-APG-Example-Pages#test-files).
    * Defined: [test/index.js](https://github.com/w3c/aria-practices/tree/master/test/index.js)

### Interact with browser using SeleniumJS

* We use [SeleniumJS](https://www.npmjs.com/package/selenium-webdriver) to interact with and query the state of the web browser. 
* Used to:
    * Load URL, refresh page
    * Send key presses and clicks
    * Query the state of the webpage
    * Send code to execute in the browser
* Selenium API is implemented by Geckodriver, which talks to the Marionette component of a Firefox browser.
    * We use Firefox because it has a headless option we can specify when running in the browser.
* Selenium is a standard who's work is on going. Selenium project maintains SeleniumJS.
* Documentation less good. See many code examples in the [existing documentation](https://github.com/w3c/aria-practices/wiki/Regression-Tests-for-APG-Example-Pages/_edit#seleniumjs)

### Further examples

Attribute tests: [slider.js](https://github.com/w3c/aria-practices/blob/master/test/tests/slider-1.js#L60) 

Keyboard interaction tests: [combobox-autocomplete-both.js](https://github.com/w3c/aria-practices/blob/master/test/tests/combobox-autocomplete-both.js#L158).

### Test writing norms

All test seek a balance between readability and maintainability. These test err on the side of readability.

Selectors and dom structures used in "ex" object. Dom specific structure contained in help functions. If you change the example, we hope the test will remain the same.
* [slider.js](https://github.com/w3c/aria-practices/blob/master/test/tests/slider-1.js) 
* [combobox-autocomplete-both.js](https://github.com/w3c/aria-practices/blob/master/test/tests/combobox-autocomplete-both.js)
* [dataGrids.js](https://github.com/w3c/aria-practices/blob/bocoup/test/tests/dataGrids.js)

### Failing Tests

If a test fails, report a bug and use [`ariaTest.failing`](https://github.com/w3c/aria-practices/pull/898)

### Coverage Report

Coming soon:
```
npm run coverage-report
```

Reports:
* Which table rows are missing `data-test-ids`
* Which examples do not have corresponding tests

### Things to work on

* Some tests are flaky
    * Loading webpages (handling with longer wait time when running on CI)
    * Occasional race conditions 
* Firefox would occasionally crash on the CI when running concurrent tests. Geckodriver devs had trouble debugging the issue as I couldn't get the crash logs.

### Workarounds for known bugs

* To send a space key press, use `sendKeys(Key.SPACE)` if the element is an `input` element, otherwise use `sendKeys(' ')`. ([Details](https://github.com/w3c/aria-practices/issues/1358#issuecomment-606966971))