## Agenda for July 23, 2019

**DRAFT COPY generated from July 9**

Setup and review agenda -- 5 minutes.

### Future meeting agendas

Start at 11:05 -- 3 minutes.

* Next meeting: July 30
* Any topic requests for future agendas?

### ARIA-APG Release 4 Publication

Start at 11:08 -- 2 minutes.

* CFC approved; in final stages of publication preparation.
* Expect publication to w3.org this week.

### Disabled Days in Date Picker Dialog

* In commit [ecdb87a](https://github.com/w3c/aria-practices/commit/ecdb87a55dceed94ce0460bafc80d99c96757f3a), we fixed a bug in the calendar grid of the [date picker dialog example](http://w3c.github.io/aria-practices/examples/dialog-modal/datepicker-dialog.html).
* Days from the previous or next month in the grid are disabled, e.g., are not focusable. Clicking them was generating an error.
* The fix causes the calendar to display the previous month if a day from the previous month is clicked or the next month to display if a day from the next month is clicked.
* Is this the behavior we want?
* Alternatively, clicking those days could do nothing, or clicking could cause them to be selected.

### Combobox date picker update

* Goal: use as example to model desired revisions to combobox spec where aria-controls replaces aria-owns in the 1.0 model.
* [View WIP](https://raw.githack.com/w3c/aria-practices/issue34-date-picker-examples/examples/combobox/aria1.1pattern/combo-11-datepicker.html)
* [PR 1017](https://github.com/w3c/aria-practices/pull/1017)
* Review recent updates

### ARIA list structure

* [ARIA issue 1011: Use of group within list is unclear](https://github.com/w3c/aria/issues/1011)
* ARIA WG asked APG TF to investigate.

### Guidance for aria-level

Start at 11:45 -- 10 minutes.

* [View WIP on aria-level guidance](https://raw.githack.com/w3c/aria-practices/issue259-aria-level-guidance/aria-practices.html#aria-level)
* Discuss type of language to use for aria-level guidance for tablist and grid.
* [Related ARIA issue 915](https://github.com/w3c/aria/issues/915)

## Meeting Resources

* [Prior meeting (July 9) minutes](https://www.w3.org/2019/07/09-aria-apg-minutes.html)
* [[All Meetings|Meetings]]
* [All Git Issues](https://github.com/w3c/aria-practices/issues)
* [Editor's draft on github pages](http://w3c.github.io/aria-practices/)
* [Raw.Githack view of master branch](https://raw.githack.com/w3c/aria-practices/master/aria-practices.html)
* [Current Public Working Draft on w3.org/tr](http://www.w3.org/TR/wai-aria-practices-1.1/)
* [Defects open in bugzilla](https://www.w3.org/Bugs/Public/buglist.cgi?component=Practices&list_id=45642&product=ARIA&resolution=---)

