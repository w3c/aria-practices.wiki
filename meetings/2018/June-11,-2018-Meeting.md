## Agenda for June 11, 2018

### Structural roles section for APG 1.2

* [Milestone for 1.2 APG Working Draft 1](https://github.com/w3c/aria-practices/milestone/7)

### Navigation menubar updates

* Jon created [pull 707](https://github.com/w3c/aria-practices/pull/707) for:
    * [Issue 592: parent menuitems should contain the `menu` element that contains the items in their submenu](https://github.com/w3c/aria-practices/issues/592)
    * [Issue 159: Develop navigation menubar example that overloads parent menuitems with a navigationn target](https://github.com/w3c/aria-practices/issues/159)
* Pull 707 has conflicts.
* Discuss menuitem on li vs link.
* Do we want to address 159 in this release; more contraverscy  on that topic since we created the issue. Should 159 be a separate example?
* Does issue 532 conflict with issue 159:
    * [Issue 532](https://github.com/w3c/aria-practices/issues/532) suggests using buttons instead of links in the menubar.
    * [Issue 159](https://github.com/w3c/aria-practices/issues/159) says make links in the menubar work like links as well as open a submenu.

### Escape key in editor menubar

Since we merged in Carolyn's fixes for the editor menubar, is issue 451 closed for the editor menubar?
* [Editor menubar example](http://w3c.github.io/aria-practices/examples/menubar/menubar-2/menubar-2.html)
* [Issue 451:When focus is in a menubar, shouldn't escape close any open submenus?](https://github.com/w3c/aria-practices/issues/451)

### Alert dialog example

* [Issue 101: Develop example of alert dialog design pattern](https://github.com/w3c/aria-practices/issues/101)
* [Pull request 688 from Evan](https://github.com/w3c/aria-practices/pull/688)
* [Evan's Alert dialog](https://rawgit.com/sh0ji/aria-practices/alertdialog-example/examples/dialog-modal/alertdialog.html)
* [Evan's Modal dialog](https://rawgit.com/sh0ji/aria-practices/alertdialog-example/examples/dialog-modal/dialog.html)
* Ann noted:
    * In modal dialog, HTML Source Code: all text is displayed in red instead of black, blue and red like in Alert Dialog Example..
    * On alert dialog page: Role, Property, State, and Tabindex Attributes > aria-describedby="IDREF": remove bullet as there is only one statement for that row.

### Treegrid example and pattern

* [Jon's updated version of example page](https://rawgit.com/jongund/aria-practices/treegrid/examples/treegrid/treegrid-1.html)
* [Example in Current treegrid branch](https://rawgit.com/w3c/aria-practices/treegrid/examples/treegrid/treegrid-1.html)
* [Issue 132: Develop example of tree grid design pattern](https://github.com/w3c/aria-practices/issues/132)

Question: Should we demonstrate the three modes on one page like in current treegrid branch? Or, should we remove them and have separate example pages.

### Code reviews for APG regression test project

* Once the project is running and the contractor is making pull requests, we will need to have code reviews of contractor's work.
* Initial reviews are for integration of webdriverIO into Travis.
* Subsequent reviews are of the actual test assertions to make sure they are complete and testing the right stuff in an effective way.
* Jesse and Tatiana from Facebook AX engineering will be helping out.
* Are there others who can commit to some number of reviews of the JavaScript?

### Update Release 2 Progress Tracker

1. [[Release 2 plan | APG-1.1-Release-2-Plan]]
1. Update status for projects in flight

### Future meetings and other business

* July 2: no meeting due to holidays
* July 23: No meeting since both Matt and James will be on vacation
* July 30: No meeting since both Matt and James will be on vacation

## Meeting Resources

* [This meeting's minutes](https://www.w3.org/2018/06/11-aria-apg-minutes.html)
* [Prior Meeting (June 4) Minutes](https://www.w3.org/2018/06/04-aria-apg-minutes.html)
* [[All Meetings|Meetings]]
* [All Git Issues](https://github.com/w3c/aria-practices/issues)
* [Editor's draft on github pages](http://w3c.github.io/aria-practices/)
* [RawGit of master branch](https://rawgit.com/w3c/aria-practices/master/aria-practices.html)
* [Current Public Working Draft on w3.org/tr](http://www.w3.org/TR/wai-aria-practices-1.1/)
* [Defects open in bugzilla](https://www.w3.org/Bugs/Public/buglist.cgi?component=Practices&list_id=45642&product=ARIA&resolution=---)

