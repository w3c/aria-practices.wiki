# Example Pages

The regression tests test the behavior of example implementations of an WAI-ARIA Design Pattern or Widget.

1. See the [slider](https://w3c.github.io/aria-practices/#slider) design pattern. It contains two examples:
    * [Horizontal Slider Example](https://w3c.github.io/aria-practices/examples/slider/slider-1.html).
    * [Slider Examples with aria-orientation and aria-valuetext](https://w3c.github.io/aria-practices/examples/slider/slider-2.html)
3. The regression tests test the behavior and structure of the widget under the ["Example"](https://w3c.github.io/aria-practices/examples/slider/slider-1.html#ex_label) heading.
4. Each regression test of the widget is mapped to a row in the following tables:
    * [Keyboard Support](https://w3c.github.io/aria-practices/examples/slider/slider-1.html#kbd_label)
    * [Role, Property, State, and Tabindex Attributes](https://w3c.github.io/aria-practices/examples/slider/slider-1.html#rps_label)
5. Each row has a "data-test-id" to match the test to the row. Two rows can use the same data-test-id if it makes sense to test both rows in a single test (for example, the tabindex rows in this example). The row serves as documentation for the test, it describes what the test is testing.