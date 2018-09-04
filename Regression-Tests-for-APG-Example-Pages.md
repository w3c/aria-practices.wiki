The APG Regression Tests test the example implementations of the WAI-ARIA Authoring Practice Guides design patterns and widgets. They are not generalizable tests of the design patterns or widgets because they tests only one of many different possible implementations of the design pattern or widget.

The example implementations can be found under the "Example" heading for each design pattern or widget. For example, in the [Tree View](https://w3c.github.io/aria-practices/#TreeView) design pattern description under the "example" heading, there are links to four example implementations of the Tree View pattern:
- [File Directory Treeview Example Using Computed Properties](https://w3c.github.io/aria-practices/examples/treeview/treeview-1/treeview-1a.html). 
- [File Directory Treeview Example Using Declared Properties](https://w3c.github.io/aria-practices/examples/treeview/treeview-1/treeview-1b.html). 
- [Navigation Treeview Example Using Computed Properties](https://w3c.github.io/aria-practices/examples/treeview/treeview-2/treeview-2a.html). 
- [Navigation Treeview Example Using Declared Properties](https://w3c.github.io/aria-practices/examples/treeview/treeview-2/treeview-2b.html). 

The regression tests test the attributes and keyboard interactions as they are described on the example pages linked above. On each example page you will see tables with names similar to:
- "Keyboard Support"
- "Role, Property, State, and Tabindex Attributes".

Each row of these tables corresponds to a regression test. The table rows contain the attribute `data-test-id`, the value of which is referenced in the name of the corresponding regression test. If a test fails, it indicates a bug in the implementation of the example widget according to the description in these tables. Be sure to check, however, that the documentation does not contain any mistakes or bugs as well!

The test names all have the format:

`<test file name> › <example file location> [data-test-id="<string>"]: <test description>`

For example, the test of the `end` key behavior for the first [tree view example](https://w3c.github.io/aria-practices/examples/treeview/treeview-1/treeview-1a.html) looks like:

`treeview-1a › treeview/treeview-1/treeview-1a.html [data-test-id="key-end"]: key end moves focus`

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

Coming soon!