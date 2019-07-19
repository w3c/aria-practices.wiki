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

### ARIA Issue 1011


### Should aria-details be part of accessible descriptions section?

Start at 11:10 -- 15 minutes.

* [Section 5.1 on aria-details](http://w3c.github.io/aria-practices/#describing_with_aria-details)
* [aria-details mapping](https://github.com/w3c/aria-practices/issues/1050#issuecomment-507402479)

### Other naming and describing feedback

Start at 11:25 -- 5 minutes.

* [Feedback issue 1050](https://github.com/w3c/aria-practices/issues/1050)
* [PR 1062 with revisions to address feedback in issue 1050](https://github.com/w3c/aria-practices/pull/1062) 

### Date picker dialog

Start at 11:30 - 5 minutes

* [PR 1054 to add date picker dialog example](https://github.com/w3c/aria-practices/pull/1054)
* [Link to view example WIP](https://raw.githack.com/w3c/aria-practices/issue1046-datepicker-dialog/examples/dialog-modal/datepicker-dialog.html)
* Should we remove aria-controls from previous/next month/year buttons inside dialog?
* How should we refer to the button that opens the dialog, "Calendar" or "Choose Date"?
* Editorial preference question: When refering to names of elements in prose, e.g., Next Month button, should the name be quoted or otherwise styled?

### Reviews for other R4 examples

Start at 11:30 -- 15 minutes.

* [PR 1070: disclosure menu example](https://github.com/w3c/aria-practices/pull/1070)
* [Auto-Rotating Image Carousel](https://github.com/w3c/aria-practices/pull/1018)
* [Tooltip on Toolbar](https://github.com/w3c/aria-practices/pull/1069)
* [Date Picker Spin Button](https://github.com/w3c/aria-practices/pull/1053)

### Guidance for aria-level

Start at 11:45 -- 10 minutes.

* [PR 1003](https://github.com/w3c/aria-practices/pull/1003)
* [View draft aria-level guidance](https://pr-preview.s3.amazonaws.com/bocoup/aria-practices/pull/1003.html)
* Ready for review
* Discuss tablist and grid guidance

## Meeting Resources

* [Prior meeting (July 9) minutes](https://www.w3.org/2019/07/09-aria-apg-minutes.html)
* [[All Meetings|Meetings]]
* [All Git Issues](https://github.com/w3c/aria-practices/issues)
* [Editor's draft on github pages](http://w3c.github.io/aria-practices/)
* [Raw.Githack view of master branch](https://raw.githack.com/w3c/aria-practices/master/aria-practices.html)
* [Current Public Working Draft on w3.org/tr](http://www.w3.org/TR/wai-aria-practices-1.1/)
* [Defects open in bugzilla](https://www.w3.org/Bugs/Public/buglist.cgi?component=Practices&list_id=45642&product=ARIA&resolution=---)

