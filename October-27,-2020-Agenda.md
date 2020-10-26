## Agenda Draft for October 27, 2020

### Setup and review agenda

Start at 11:00 -- 4 minutes.

### Future meeting agendas

Start at 11:04 -- 1 minute

* Next meeting: October 27, 2020
* Any topic requests for future agendas?
* Priorities: [[APG 1.2 Release 1 Plan |APG-1.2-Release-1-Plan]]

### TPAC meeting on APG Redesign

Start at 11:05 - 3 minutes

Just a reminder:
* Please pre-read: [WAI/ARIA APG Redesign/ - W3C Wiki](https://www.w3.org/wiki/WAI/ARIA_APG_Redesign/#ARIA_APG_Redesign)
* Then attend: Thursday Oct 15, 8:00 AM Pacific for 1 hour 45 minutes.
* Call in info available on [meeting agenda page](https://www.w3.org/WAI/ARIA/wiki/Meetings/APG_EO_Joint)


### Status of 1.2 release 1

Start at 11:08 - 3 minutes

Quick summary of what we have remaining:
* [[APG 1.2 Release 1 Plan |APG-1.2-Release-1-Plan]]
* Plan to finish in November
* Three items are still work in progress:
   * Jon: [Issue 1526 to revise Navigation Tree Example to match Disclosure Navigation Example](https://github.com/w3c/aria-practices/issues/1526)
   * Val: [Codepen Button Implementation Project](https://github.com/w3c/aria-practices/projects/31)
   * Matt: [Guidelines for aria-level attribute](https://github.com/w3c/aria-practices/pull/1109)

### Update on APG examples code review documentation

Start at 11:11 - 7 minutes

Updating  our code guide:
* Work to draft new version in [Issue #1180: Draft guidance on code readability](https://github.com/w3c/aria-practices/issues/1180)
* [Code review checklist](https://github.com/w3c/aria-practices/wiki/Pull-Request-Review-Checklist#review-checklist)
* [Code review  process](https://github.com/w3c/aria-practices/wiki/Pull-Request-Review-Process#code-review)

Related pull requests needing review from Jon and Sarah:
* Note: these will impact open PRs. However, errors should be able to be fixed automatically.
* [Infrastructure: Add Prettier Stylelint config by nschonni · Pull Request #1554 · w3c/aria-practices](https://github.com/w3c/aria-practices/pull/1554)
* [Infrastructure: Add Prettier ESLint config by nschonni · Pull Request #1553 · w3c/aria-practices](https://github.com/w3c/aria-practices/pull/1553)

### Update on infrastructure changes

Start at 11:18 - 7 minutes

Completed so far:
* Support for Codepen button implemented in template; implementing support on example pages is WIP.
* Using GitHub Action for regression test, ESLint, Stylelint, cspell, and deploy
* Regression coverage report now showing in a PR comment
* Fixed Dependabot

WIP:
* **Need review!** Valerie addressed Jon's feedback about CSS  loading - [Add codepen button to examples - part 1! by spectranaut · Pull Request #1532 · w3c/aria-practices](https://github.com/w3c/aria-practices/pull/1532#issuecomment-700719169)
* **Need review!** [Codepen button should show only when resources loaded by spectranaut · Pull Request #1533 · w3c/aria-practices](https://github.com/w3c/aria-practices/pull/1533)
* CI for examples/index.html syncing; not yet sure about approach
* swwitch HTML linting to GitHub Actions

FYI:
* [How to add the Open In Codepen button to an example page · w3c/aria-practices Wiki](https://github.com/w3c/aria-practices/wiki/How-to-add-the-Open-In-Codepen-button-to-an-example-page)
* May want to include codepen changes in in-flight PRs to existing examples. If so, move appropriate card in the [Codepen Button Implementation Project](https://github.com/w3c/aria-practices/projects/31)


### Keyboard nav among sections

Start at 11:25 - 10 minutes

[Define area navigation key command and behavior · Issue #1546 · w3c/aria-practices](https://github.com/w3c/aria-practices/issues/1546)

Questions:
* Any objections to moving forward with suggested key assignments?
* Agree with using in:
   * Window splitter example
   * non-modal dialog example
   * feed example
   
### Hiding labeling content referenced by aria-labelledby

Start at 11:35 -- 10 minutes

[Listbox Example with Grouped Options: Apply aria-hidden to option group label by WilcoFiers · Pull Request #1528 · w3c/aria-practices](https://github.com/w3c/aria-practices/pull/1528#pullrequestreview-499600875)

Discussion:
* PR proposes using aria-hidden to hide the content that is referenced by aria-labelledby  to generate the option group label
* Objective of PR is to avoid rendering labeling content in the option list, reducing screen reader verbosity
* We have lots of patterns that use aria-labelledby
* Same idea came up when writing accessible naming section
* We have not previously supported using aria-hidden to do this
* Rationale: Using aria-hidden to hide visible text is a risky practice, and it    is problematic for sighted assistive tech users
* Should we close this PR without merging with    this rationale?

### Navigation tree view revisions

Start at 11:45 - 10 minutes

* Preview proposed new [Navigation Treeview Example Using Computed Properties](https://raw.githack.com/w3c/aria-practices/update-tree-nav/examples/treeview/treeview-navigation.html#home)
* PR: [Update tree nav by jongund · Pull Request #1558 · w3c/aria-practices](https://github.com/w3c/aria-practices/pull/1558)

### Open open pull requests requiring review!

Start at 11:55 -- 5 minutes

1. [Update menubutton examples: High Contrast Support and APG Coding Practices by jongund · Pull Request #1401](https://github.com/w3c/aria-practices/pull/1401)
   * Done but need:
   * Approving review from Mark about button border changes in HCM
   * Rewording of HCM focus indicator documentation (see comment from Matt)
2. [Color Picker Slider Example: Improve high contrast support, Conformance with APG coding practices, and mobile support by jongund · Pull Request #1472](https://github.com/w3c/aria-practices/pull/1472)

[APG open pull requests](https://github.com/w3c/aria-practices/pulls?q=is%3Apr+is%3Aopen+)

## Meeting Resources

* [Minutes for this meeting](https://www.w3.org/2020/10/13-aria-apg-minutes.html)
* [Prior Meeting (September 29) Minutes](https://www.w3.org/2020/09/29-aria-apg-minutes.html)
* [[All Meetings|Meetings]]
* [All Git Issues](https://github.com/w3c/aria-practices/issues)
* [Editor's draft on github pages](http://w3c.github.io/aria-practices/)
* [Raw.Githack view of master branch](https://raw.githack.com/w3c/aria-practices/master/aria-practices.html)
* [Current Public Working Draft on w3.org/tr](http://www.w3.org/TR/wai-aria-practices-1.1/)
* [Defects open in bugzilla](https://www.w3.org/Bugs/Public/buglist.cgi?component=Practices&list_id=45642&product=ARIA&resolution=---)

