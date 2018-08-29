## Agenda for August 27, 2018

### Issue 605: distinguishing menuitemcheckbox from menuitemradio

* Carolyn has mocked up some ideas for resolving [issue 605](https://github.com/w3c/aria-practices/issues/605).
* She's looking for feedback in [PR 853](https://github.com/w3c/aria-practices/pull/853)
* [Initial proposal](https://rawgit.com/carmacleod/aria-practices/issue605/examples/menubar/menubar-2/menubar-2.html)

### Datepicker proposal

* [View of Jon's initial proposal for example page in rawgit](https://rawgit.com/jongund/aria-practices/datepicker/examples/datepicker/css/datepicker.css)
* [Issue 57 calls for a datepicker pattern](https://github.com/w3c/aria-practices/issues/57)
* [Issue 534 calls for example of combobox that opens a dialog](https://github.com/w3c/aria-practices/issues/534)

Editorial proposal:
1. Put this datepicker in combobox section.
2. Consider making some other datepickers in examples for other patterns, e.g., spin button.
3. Later, for issue 57, make a section that references the various datepickers throughout the guide. That section could provide guidance on how to choose a pattern for a datepicker.

### Spin button guidance for aria-invalid

As part of resolution to [issue 704](https://github.com/w3c/aria-practices/issues/704), Seeking consensus to add the following guidance to the spin button pattern as proposed in [PR 825](https://github.com/w3c/aria-practices/pull/825):

>The spinbutton element has aria-invalid set to true if the value is outside the allowed range. Note that most implementations prevent input of invalid values, but in some scenarios, blocking all invalid input may not be practical.

### Spinbutton structure

* Discuss [Issue 826: allowed structures for sppinbuttons](https://github.com/w3c/aria-practices/issues/826)
* Should ARIA spec be modified to be mor explicit about structure?

### Alert dismissing and hiding

The [ARIA specification for alert](https://www.w3.org/TR/wai-aria-1.1/#alert) includes the following two sentences:

>Since alerts are not required to receive focus, content authors SHOULD NOT require users to close an alert.

And:

>If an alert requires focus to close the alert, then content authors SHOULD use alertdialog instead.

The [APG Alert pattern](https://www.w3.org/TR/wai-aria-practices/#alert) says:

>It is also important to avoid designing alerts that disappear automatically. An alert that disappears too quickly can lead to failure to meet [WCAG 2.0 success criterion 2.2.3.]https://www.w3.org/TR/UNDERSTANDING-WCAG20/time-limits-no-exceptions.html()

* "too quickly" is ambiguous.
* If alerts do not disappear automatically and cannot not have a close icon, when do they go away?
* Isn't it possible to give an alert a focusable close icon even if it does not appear in a dialog that steels focus?

Related issues:
* [Issue 663: Dismissing alerts](https://github.com/w3c/aria-practices/issues/663)
* [Issue 756: Disappearing toaster alert in alert dialog](https://github.com/w3c/aria-practices/issues/756)

### Future meetings and other business

* September 3: no meeting due to US Labor Day holiday.

## Meeting Resources

* [This meeting's minutes](https://www.w3.org/2018/08/27-aria-apg-minutes.html)
* [Prior meeting (Aug 20) minutes](https://www.w3.org/2018/08/20-aria-apg-minutes.html)
* [[All Meetings|Meetings]]
* [All Git Issues](https://github.com/w3c/aria-practices/issues)
* [Editor's draft on github pages](http://w3c.github.io/aria-practices/)
* [RawGit of master branch](https://rawgit.com/w3c/aria-practices/master/aria-practices.html)
* [Current Public Working Draft on w3.org/tr](http://www.w3.org/TR/wai-aria-practices-1.1/)
* [Defects open in bugzilla](https://www.w3.org/Bugs/Public/buglist.cgi?component=Practices&list_id=45642&product=ARIA&resolution=---)
