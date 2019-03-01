## Agenda for February 11, 2019

Setup and review agenda -- 3 minutes.

### ARIA and AT Project Update

Start at 10:03 -- 3 minutes

### House keeping update

Start at 10:06 - 5 minutes

* Update on [pull 856 to integrate editor config into build process](https://github.com/w3c/aria-practices/pull/856)
   * Are there unintentional changes to binaries?
   * Do we have eclint and eslint fixing running automatically? If so, when? Where is that controlled?
* After merging 856 to master, Matt will merge to all active branches.
* Next house keeping task: [Pull 841to integrate CSpell into build process](https://github.com/w3c/aria-practices/pull/841)


### Date Picker Combo Box Example

Start at 10:11 -- 10 minutes

* [Develop example of date picker design pattern using a combobox that opens a dialog issue #34](https://github.com/w3c/aria-practices/issues/34)
* Questions we have:
    * Where should focus go after a date is chosen from the grid in the dialog? If it goes to the text field, that pops open mobile keyboards. If it goes to the down arrow icon, it is confusing for screen reader and keyboard users who moved focus into the dialog from the text field with down arrow.
    * When should the dialog be visually displayed? It is very common for calendars to display when the text field is focused or clicked. Does that mean the user has to move focus out of the input to get the calendar to disappear?

### Issue triage

Start at 10:21 -- 10 minutes

* Triage open issues missing labels
* Triaged issues have:
    * One of the labels that indicates type of issue: bug, enhancement, editorial, documentation, maintenance
    * One of the labels that indicates part of APG: code example, pattern, guidance
    * A milestone indicating target resolution date
    * If related to a pattern or code example, it is assigned to a project.
* [Unlabeled issues](https://github.com/w3c/aria-practices/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aopen+no%3Alabel)

### Editorial guidelines -- Comma and Quote Placement

Start at 10:31 -- 5 minutes

* The specific section to look at is [CMS section 6.9](https://www.chicagomanualofstyle.org/book/ed17/part2/ch06/psec009.html).

### Future meetings and other business

Start at 10:36 -- 4 minutes.

* No meeting February 18 due to US President's day holiday.
* Next meeting: [[February 25 agenda|February-25,-2019-Meeting]]. Other topics?
* Other business for future agendas?
* No meeting March 11 do to CSUN

### PR Review Tutorial

Start at 10:40 -- 20 minutes

People who are proficient at PR review may drop if they like. Although, it would be nice to have a couple to stay around and contribute to the discussion.

[Training Pull Request 985](https://github.com/w3c/aria-practices/pull/985)

## Meeting Resources

* [Minutes for this meeting](https://www.w3.org/2019/02/11-aria-apg-minutes.html)
* [Prior meeting (February 4) minutes](https://www.w3.org/2019/02/04-aria-apg-minutes.html)
* [[All Meetings|Meetings]]
* [All Git Issues](https://github.com/w3c/aria-practices/issues)
* [Editor's draft on github pages](http://w3c.github.io/aria-practices/)
* [Raw.Githack view of master branch](https://raw.githack.com/w3c/aria-practices/master/aria-practices.html)
* [Current Public Working Draft on w3.org/tr](http://www.w3.org/TR/wai-aria-practices-1.1/)
* [Defects open in bugzilla](https://www.w3.org/Bugs/Public/buglist.cgi?component=Practices&list_id=45642&product=ARIA&resolution=---)
