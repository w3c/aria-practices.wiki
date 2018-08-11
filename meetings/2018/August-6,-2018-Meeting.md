## Agenda for August 6, 2018

### Review APG 1.1 Release 3 Plan

* Publication target: December 2018
* [Plan summary on Wiki](https://github.com/w3c/aria-practices/wiki/APG-1.1-Release-3-Plan)
* Confirm Jon working on both patterns and examples (not just examples). Both are required to be included in the release.

### Handling invalid spinbutton input

* [Issue 704: Spinbutton: What should aria-valuenow be when a user gives invalid input, when should it update?](https://github.com/w3c/aria-practices/issues/704)
* [Spec for aria-valuenow](https://www.w3.org/TR/wai-aria-1.1/#aria-valuenow)

Questions asked in the issue:
1. What should the value of aria-valuenow be when a user provides invalid input? Should aria-valuenow not change? Should it be set back to some default when the spinbutton loses focus? Should the input be undone by reverting to the previous value?
2. What should aria-valuenow be when the user deletes the text in the spinbutton?
3. Would the WG consider adding instructions to set aria-invalid on spinbuttons when the value is invalid, either because it's nonsense or because it's outside of the specified range?

### WCAG requirements for tooltip

[Issue 811: Possible conflict between role tooltip and WCAG 2.1 Success Criterion 1.4.13 Content on Hover or Focus](https://github.com/w3c/aria-practices/issues/811)

Issue 1: APG [tooltip pattern](https://www.w3.org/TR/wai-aria-practices-1.1/#tooltip) says:

>If the tooltip is invoked when the trigger element receives focus, then it is dismissed when it no longer has focus (onBlur). If the tooltip is invoked with mouseIn, then it is dismissed with on mouseOut.

[WCAG 2.1 1.4.13 Content on Hover or Focus](https://www.w3.org/TR/WCAG21/#content-on-hover-or-focus) says:

>If pointer hover can trigger the additional content, then the pointer can be moved over the additional content without the additional content disappearing. The additional content remains visible until the hover or focus trigger is removed, the user dismisses it, or its information is no longer valid.

In the ARIA spec it is the triggering element (link/button) only that controls the show/hide of the tooltip content (additional content). This conflicts with the WCAG spec where focus needs to encompass the trigger and additional content.

Issue 2: [Understanding Success Criterion 1.4.13: Content on Hover or Focus](https://www.w3.org/WAI/WCAG21/Understanding/content-on-hover-or-focus.html)

role=tooltip does not allow active embedded elements, however, the WCAG 2.1 spec states:

>Provide a mechanism to easily dismiss the additional content, such as by pressing Escape or selecting a close button.

### aria-controls and aria-expanded on tabs

* Bryan raised [Issue 459: Manual activation tabs is confusing when aria-selected alone is seperate from focus](https://github.com/w3c/aria-practices/issues/459)
* Should this drive some browser requirements to aria-controls or raise JAWS bug? See [ARIA issue 531](https://github.com/w3c/aria/issues/531)
* Appropriateness of aria-expanded on tab elements?

### Purpose and intended effect of separators in menus

* [Issue 614: Question about how role="separator" is supposed to work in Menu widgets](https://github.com/w3c/aria-practices/issues/614)
* Issue describes level of support in various AT/browser combinations.
* Raises the question of purpose; only to support reading mode/touch?
* Should separators be labeled? Or, should there only be labeling if using a group, which should be announced in forms/focus mode?

### Future meetings and other business

* September 3: no meeting due to US Labor Day holiday.

## Meeting Resources

* [This meeting's minutes](https://www.w3.org/2018/08/06-aria-apg-minutes.html)
* [Prior meeting (Jly 16) minutes](https://www.w3.org/2018/07/16-aria-apg-minutes.html)
* [[All Meetings|Meetings]]
* [All Git Issues](https://github.com/w3c/aria-practices/issues)
* [Editor's draft on github pages](http://w3c.github.io/aria-practices/)
* [RawGit of master branch](https://rawgit.com/w3c/aria-practices/master/aria-practices.html)
* [Current Public Working Draft on w3.org/tr](http://www.w3.org/TR/wai-aria-practices-1.1/)
* [Defects open in bugzilla](https://www.w3.org/Bugs/Public/buglist.cgi?component=Practices&list_id=45642&product=ARIA&resolution=---)
