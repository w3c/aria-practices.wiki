## Agenda for September 15, 2020

### Setup and review agenda

Start at 11:00 -- 4 minutes.

### Future meeting agendas

Start at 11:04 -- 1 minute

* Next meeting: September 15, 2020
* Any topic requests for future agendas?
* Priorities: [[APG 1.2 Release 1 Plan |APG-1.2-Release-1-Plan]]


### APG examples code review update

Start at 11:05 - 5 minutes

Finishing our code guide:
* Work to draft new version in [Issue #1180: Draft guidance on code readability](https://github.com/w3c/aria-practices/issues/1180)
* [Code review checklist](https://github.com/w3c/aria-practices/wiki/Pull-Request-Review-Checklist#review-checklist)
* [Code review  process](https://github.com/w3c/aria-practices/wiki/Pull-Request-Review-Process#code-review)

### Color contrast of selected date in Date Picker grids

Start at 11:10 - 5 minutes

* [Draft Pull Request #1479: Date Picker Calendar Grids: Fix color contrast for selected date by carmacleod](https://github.com/w3c/aria-practices/pull/1479)
* Do we know how we want to resolve this issue?
* Jon raised a related HCM issue. Do we know how we want to resolve that? Same pr?


### Site navigation systems (menus) plan

Start at 11:15 - 20 minutes

Discuss plan to resolve [Issue 89: Draft site navigation guidance section that addresses choosing among structures, disclosures, menus, grids, toolbars, trees, etc.](https://github.com/w3c/aria-practices/issues/89)

Proposal:
Plan to resolve this issue:

1. Revise nav tree example to represent mythical university, emulating behavior of disclosure nav pattern.
1. Remove or modify navigation menu button example: If we keep, should it be a single button that shows the top-level of the nav?
1. Merge initial version of navigation systems pattern.
1. Modify introduction of examples included in navigation systems pattern, including appropriate cautionary notes where appropriate:
   1. Modify introduction of disclosure example to link to site navigation pattern.
   1. Modify introduction of menubar navigation example to caution against inappropriate use and link to navigation system pattern.
   1. Modify introduction of tree view navigation example to caution against inappropriate use and link to navigation system pattern.
1. Modify menubar navigation example to replicate behavior of disclosure example:
    1. Eliminate loading of separate pages
   1. Implement aria-current
1. Consider additional examples and issues to address:
   1. Is there other guidance that should be included in or linked to from the navigation systems pattern?
   1. Should we build more examples, e.g., tabbed navigation, megamenu?

### Review open pull requests 

Start at 11:35 -- 20 minutes

Note: After Valerie completes a re-review of changes based on her review, the process will be complete for:
[carousel Example with buttons for slide control: Improve High Contrast Support and implementation of APG Programming Practices by jongund · Pull Request #1387](https://github.com/w3c/aria-practices/pull/1387)

Proposed top priorities for review process this week:
1. [Update menubutton examples: High Contrast Support and APG Coding Practices by jongund · Pull Request #1401](https://github.com/w3c/aria-practices/pull/1401)
2. [Color Picker Slider Example: Improve high contrast support, Conformance with APG coding practices, and mobile support by jongund · Pull Request #1472](https://github.com/w3c/aria-practices/pull/1472)
3. [Infrastructure: Add support for opening examples in CodePen by spectranaut · Pull Request #1110](https://github.com/w3c/aria-practices/pull/1110)

[APG open pull requests](https://github.com/w3c/aria-practices/pulls?q=is%3Apr+is%3Aopen+)

## Meeting Resources

* [Minutes for this meeting](https://www.w3.org/2020/09/15-aria-apg-minutes.html)
* [Prior Meeting (September 1) Minutes](https://www.w3.org/2020/09/01-aria-apg-minutes.html)
* [[All Meetings|Meetings]]
* [All Git Issues](https://github.com/w3c/aria-practices/issues)
* [Editor's draft on github pages](http://w3c.github.io/aria-practices/)
* [Raw.Githack view of master branch](https://raw.githack.com/w3c/aria-practices/master/aria-practices.html)
* [Current Public Working Draft on w3.org/tr](http://www.w3.org/TR/wai-aria-practices-1.1/)
* [Defects open in bugzilla](https://www.w3.org/Bugs/Public/buglist.cgi?component=Practices&list_id=45642&product=ARIA&resolution=---)

