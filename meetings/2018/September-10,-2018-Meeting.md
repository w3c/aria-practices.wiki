## Agenda for September 10, 2018

**Incomplete Draft -- Significant Revisions Pending**

### Alert dismissing and hiding

(Continuation of August 27 discussion)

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

### Toolbar Plan

### Datepicker plan

* [View of Jon's initial proposal for example page in rawgit](https://rawgit.com/jongund/aria-practices/datepicker/examples/datepicker/css/datepicker.css)
* [Issue 57 calls for a datepicker pattern](https://github.com/w3c/aria-practices/issues/57)


### Future meetings and other business

* October 22 and 29: No meetings due to 2018 W3C TPAC

## Meeting Resources

* [Prior meeting (August 27) minutes](https://www.w3.org/2018/08/27-aria-apg-minutes.html)
* [[All Meetings|Meetings]]
* [All Git Issues](https://github.com/w3c/aria-practices/issues)
* [Editor's draft on github pages](http://w3c.github.io/aria-practices/)
* [RawGit of master branch](https://rawgit.com/w3c/aria-practices/master/aria-practices.html)
* [Current Public Working Draft on w3.org/tr](http://www.w3.org/TR/wai-aria-practices-1.1/)
* [Defects open in bugzilla](https://www.w3.org/Bugs/Public/buglist.cgi?component=Practices&list_id=45642&product=ARIA&resolution=---)
