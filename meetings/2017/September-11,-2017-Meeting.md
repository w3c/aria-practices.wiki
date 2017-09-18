## Agenda for September 11, 2017

### VNU Checking During Build

* [Pull 421: chore: add VNU checking](https://github.com/w3c/aria-practices/pull/421)
* Do we have needed filters? Would like help with review.

###  Combobox Project

* [Combobox Patterns and Examples Development Project](https://github.com/w3c/aria-practices/projects/7)
* Triage 4 issues

###  Combobox Pattern

* [Pattern in RawGit of combo-examples-1.1 branch](https://rawgit.com/w3c/aria-practices/combo-examples-1.1/aria-practices.html#combobox)
* [Issue 31: Draft combobox design pattern ](https://github.com/w3c/aria-practices/issues/31)

Discussion questions:
1. Does the description sufficiently describe the vast number of permutations of possible presentations and behaviors? Does it omit any important features?
2. Does the description adequately address the listbox/select/combo distinction?
3. It intentionally avoids the inherrantly confusing term "read-only combobox" to refer to a combobox restricted to a predefined set of values. Does the approach work?
4. Is the note about the ARIA 1.0 pattern adequate? Appropriately placed?
5. It currently includes all single-line textbox keys partly because we do not have a textbox pattern. Should we keep it this way?
6. Is the proposed structure for the keyboard section good?

### Examples of ARIA 1.1 Combobox with Listbox Popup

* Implementation of ARIA 1.1 [Combobox with listbox popup in combo-examples-1.1 branch](https://rawgit.com/w3c/aria-practices/combo-examples-1.1/examples/combobox/aria1.1pattern/listbox-combo.html)
* [Issue 100: Develop examples of ARIA 1.1 Combobox design pattern](https://github.com/w3c/aria-practices/issues/100)

Notes and questions:
1. We've worked only on the example code; the supporting documentation is not yet started.
2. Should the different types of autocomplete all be on one page or broken out to multiple pages?
3. Open issue to discuss with browser and screen reader devs: How should labeling be done? Should we allow the textbox and popup to have distinct labels? For example, "Fruits and Vegetables" on textbox and "Suggested Fruits and Vegetables" on the popup?

### Example of ARIA 1.1 Combobox with Grid Popup

* Implementation of ARIA 1.1 [Combobox with grid popup in combo-examples-1.1 branch](https://rawgit.com/w3c/aria-practices/combo-examples-1.1/examples/combobox/aria1.1pattern/grid-combo.html)
* [Issue 100: Develop examples of ARIA 1.1 Combobox design pattern](https://github.com/w3c/aria-practices/issues/100)

Please test interaction and presentation.

## Meeting Resources

* [This meeting's minutes](https://www.w3.org/2017/09/11-aria-apg-minutes.html)
* [Prior Meeting (August 28) Minutes](https://www.w3.org/2017/08/28-aria-apg-minutes.html)
* [[All Meetings|Meetings]]
* [All Git Issues](https://github.com/w3c/aria-practices/issues)
* [Editor's draft on github pages](http://w3c.github.io/aria-practices/)
* [RawGit of master branch](https://rawgit.com/w3c/aria-practices/master/aria-practices.html)
* [Current Public Working Draft on w3.org/tr](http://www.w3.org/TR/wai-aria-practices-1.1/)
* [Defects open in bugzilla](https://www.w3.org/Bugs/Public/buglist.cgi?component=Practices&list_id=45642&product=ARIA&resolution=---)

