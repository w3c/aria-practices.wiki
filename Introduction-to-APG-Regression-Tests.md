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
    * Two rows can use the same `data-test-id` if it makes sense to test both rows in a single test.
        * Example: the `tabindex='0'` and `tabindex='-1'` rows in the radio [group example](https://w3c.github.io/aria-practices/examples/radio/radio-1/radio-1.html) both have `data-test-id="radio-tabindex"`.
    * One row might have multiple tests.
         * The "Space Enter" row in [Menubar Keyboard Support table](https://w3c.github.io/aria-practices/examples/menubar/menubar-1/menubar-1.html#kbd1_label) and the "Space Enter" in the [Submenu Keyooard Support table](https://w3c.github.io/aria-practices/examples/menubar/menubar-1/menubar-1.html#kbd1_label) both have two tests each, one for each key.
    * `data-test-id` naming convention is not strict.
        * Attribute table: `<element or role type>-<attribute>-<attribute-value>`.
        * Keyboard table: `<table header>-<key>`.

# Test framework

## Location

* All tests are located under:
    * [test/tests](https://github.com/w3c/aria-practices/tree/master/test/tests)
* All helper functions are located under:
    * [test/utils](https://github.com/w3c/aria-practices/tree/master/test/utils)

## [Test Names and Output](https://github.com/w3c/aria-practices/wiki/Regression-Tests-for-APG-Example-Pages#understanding-regression-test-results)

Default Ava format:
```
  ✔ slider/slider-1.html [data-test-id="slider-role"]: role="slider" on div element (600ms)
  ✔ slider/slider-1.html [data-test-id="tabindex"]: "tabindex" set to "0" on sliders (124ms)
  ✔ slider/slider-1.html [data-test-id="aria-valuemax"]: "aria-valuemax" set to "255" on sliders (135ms)
...
  ✔ slider/slider-1.html [data-test-id="key-right-arrow"]: Right arrow increases slider value by 1 (4.1s)
...

```

TAP format:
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

```

## Walk through example

See the [slider.js](https://github.com/w3c/aria-practices/blob/master/test/tests/slider-1.js#L60) example for attribute tests.

See the [combobox-autocomplete-both.js](https://github.com/w3c/aria-practices/blob/master/test/tests/combobox-autocomplete-both.js#L158) example for keyboard interaction tests.

## Ava

* We use [Ava](https://github.com/avajs/ava) for test framework and assertions.
* We wrap the ava `test` call with our own [`ariaTest`](https://github.com/w3c/aria-practices/wiki/Regression-Tests-for-APG-Example-Pages#test-files).
* `t`: the ava execution object:
```
t.equal(
)
```

## SeleniumJS

* We use [SeleniumJS](https://www.npmjs.com/package/selenium-webdriver) to interact with and query the state of the web browser. 
* Selenium talks with Firefox.
    * We use firefox because it has a headless option we can specify when running in the browser.

## Selenium API

### [WebDriver Object](https://seleniumhq.github.io/selenium/docs/api/javascript/module/selenium-webdriver/index_exports_WebDriver.html)

Our test framework starts a single session for each example widget and a series of tests are then run. The session is a WebDriver object and can be reach in the individual tests via the ava execution object: `t.context.session`. You use the WebDriver object to interact with the browser in various ways. 
```
   t.context.session.get(t.context.url);
   t.context.session.getUrl();
   t.context.session.findElement();
```
```
```


* Selenium provides ways to send keys and clicks to elements in the browser. It can also read attributes or get other values from the html.
* Selenium can also be used to send scripts to execute within the browser.
