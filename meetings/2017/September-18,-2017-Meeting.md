## Agenda for September 18, 2017

### New ARIA Task Force Tools

Now that we are officially a task force, we have a new mailing list, public-aria-practices@w3.org.
Let's discuss if we want to make any operational changes.

### 3Q17 Milestone Health Check

[Milestone Goals](https://github.com/w3c/aria-practices/milestone/6):
1. Combobox: Write pattern and implement both a 1.0 and 1.1 style example with a listbox popup.
2. Multithumb slider: Update pattern and implement an example.
3. Window splitter: Update pattern and implement an example.
4. June 28 publication feedback: Triage issues; resolve any targeted for this milestone based on urgency. 

Do we need to remove or add anything?

### VNU Checking During CI Build

* [Pull 421: chore: add VNU checking](https://github.com/w3c/aria-practices/pull/421)
* Do we have needed filters? Would like help with review.

###  Combobox Pattern

* Updated the pattern based on last week's feedback.
* [Pattern in RawGit of combo-examples-1.1 branch](https://rawgit.com/w3c/aria-practices/combo-examples-1.1/aria-practices.html#combobox)

Discussion questions:
1. Does the description omit any important features?
2. Does the description adequately address the listbox/select/combo distinction?
3. The description intentionally avoids the inherrantly confusing term "read-only combobox" to refer to a combobox restricted to a predefined set of values. Does the approach work?
4. Is the note about the ARIA 1.0 pattern adequate?
5. The keyboard interaction currently includes all single-line textbox keys partly because we do not have a textbox pattern. Should we keep it this way?
6. Is the proposed structure for the keyboard section good?

### Examples of ARIA 1.1 Combobox with Listbox Popup

* Implementation of ARIA 1.1 [Combobox with listbox popup in combo-examples-1.1 branch](https://rawgit.com/w3c/aria-practices/combo-examples-1.1/examples/combobox/aria1.1pattern/listbox-combo.html)
* [Issue 100: Develop examples of ARIA 1.1 Combobox design pattern](https://github.com/w3c/aria-practices/issues/100)

Notes and questions:
1. We've worked only on the example code; the supporting documentation is not yet started.
2. Should the different types of autocomplete all be on one page or broken out to multiple pages?
3. Open issue to discuss with browser and screen reader devs: How should labeling be done? Should we allow the textbox and popup to have distinct labels? For example, "Fruits and Vegetables" on textbox and "Suggested Fruits and Vegetables" on the popup?

## Meeting Resources

* [This  Meeting's Minutes](https://www.w3.org/2017/09/18-aria-apg-minutes.html)
* [Prior Meeting (September 11) Minutes](https://www.w3.org/2017/09/11-aria-apg-minutes.html)
* [[All Meetings|Meetings]]
* [All Git Issues](https://github.com/w3c/aria-practices/issues)
* [Editor's draft on github pages](http://w3c.github.io/aria-practices/)
* [RawGit of master branch](https://rawgit.com/w3c/aria-practices/master/aria-practices.html)
* [Current Public Working Draft on w3.org/tr](http://www.w3.org/TR/wai-aria-practices-1.1/)
* [Defects open in bugzilla](https://www.w3.org/Bugs/Public/buglist.cgi?component=Practices&list_id=45642&product=ARIA&resolution=---)

