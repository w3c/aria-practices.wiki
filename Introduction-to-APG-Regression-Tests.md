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

* All tests are located under: `