# Style conventions for the ARIA Authoring Practices Guide

When writing content for the APG, please use the following conventions.

## Expressing Role, state, and property values

* Use a prepositional phrase and code tags.
* Do not quote the value.

Examples:
* set <code>role</code> to <code>listbox</code>
* <code>aria-expanded</code> changes to <code>false</code>

## Using the KBD tag

Include modifier and key name in a single tag.
example: <kbd>Control + Left Arrow</kbd>

Each ke should have its own tag.
Example: <kbd>Up Arrow</kbd> and <kbd>Down Arrow</kbd>
Not: <kbd>Up and Down Arrow</kbd>

## Describing keyboard behaviors

When naming the keys:
* Put the complete name, including modifiers, in a KBD tag.
* Capitalize each word of the name.
* Include spaces between words of the name rather than writing a single camel case word.

Examples:
* <kbd>Tab</kbd>
* <kbd>Shift + Tab</kbd>
* <kbd>Control + Shift + Up Arrow</kbd>

When expressing the behavior of a key:
* Use present tense.
* State what happens in the UI with a clear action and object of that action
Examples:
* "moves focus to the next element"
* "activates the button that has focus"
* "executes the command associated with the button" 
Do not word like:
* <kbd>Up Arrow</kbd>: will move to the previous item.
* Not: <kbd>Up Arrow</kbd> moves you up.

When making a list of key behaviors in a design pattern:
* Formatted as a list.
* each list item starts with a single key name followed by a colon.
* Do not include the tab key in the list of keys unless tab key is part of the widget operation (e.g., multi-thumb slider). Tab may or may not move focus in and out of a widget; it depends on context.
* Example: <kbd>Up Arrow</kbd>: moves focus to the previous item.

