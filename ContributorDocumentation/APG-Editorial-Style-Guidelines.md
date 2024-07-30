# Style conventions for the ARIA Authoring Practices Guide

When writing content for the APG, please use the following conventions.

## Expressing Role, state, and property values

* Use a prepositional phrase and code tags.
* Do not quote the value.
* Link to the role definition in the ARIA spec the first time the role is used within the section
  * set <code>class</code> to <code>role-reference</code>
  * set <code>href</code> to <code>#[role name]</code> eg. <code>href="#note"</code>
* Link to state and property definitions the first time they are used in a section
  * set <code>class</code> to <code>property-reference</code>
  * set <code>href</code> to <code>#[property name]</code> eg. <code>href="#aria-owns"</code>

Examples:
* set <code>role</code> to <code>listbox</code>
* <code>aria-expanded</code> changes to <code>false</code>

## Using the KBD tag

* Include modifier and key name in a single tag. example: <kbd>Control + Left Arrow</kbd>
* Capitalize each word of the name.
* Include spaces between words of the name rather than writing a single camel case word. Example: <kbd>Control + Shift + Up Arrow</kbd> not <kbd>Control + Shift + UpArrow</kbd>
* Each key should have its own tag. Example: <kbd>Up Arrow</kbd> and <kbd>Down Arrow</kbd> not <kbd>Up and Down Arrow</kbd>

## Describing keyboard behaviors

When expressing the behavior of a key:
* Use present tense.
* State what happens in the UI with a clear action and object of that action
Examples:
* "moves focus to the next element"
* "activates the button that has focus"
* "executes the command associated with the button" 
* Good phrasing: "<kbd>Up Arrow</kbd>: moves focus to the previous item."
* Bad phrasing: "<kbd>Up Arrow</kbd> moves you up."

When making a list of key behaviors in a design pattern:
* Formatted as a list.
* each list item starts with a single key name followed by a colon.
* Do not include the tab key in the list of keys unless tab key is part of the widget operation (e.g., multi-thumb slider). Tab may or may not move focus in and out of a widget; it depends on context.
* Example: <kbd>Up Arrow</kbd>: moves focus to the previous item.

## Experimental examples

