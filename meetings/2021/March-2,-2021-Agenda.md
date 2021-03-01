## Agenda  for March 2, 2021

### Setup and review agenda

Start at 11:00 -- 5 minutes.

* Any requests for change to agenda?
* Any quick announcements?
* Next meeting: March 9

### Rename default branch to main

* Wednesday March 3: "master" branch will become "main" branch.
* After rename, there are 3 commands to perform on local clones.
* [Rename the master branch · Issue #1421 · w3c/aria-practices](https://github.com/w3c/aria-practices/issues/1421)


### Sslider PRs

Plan:
1. Complete reviews and merge color viewer slider. Status: ready to merge?
2. Review and merge thermostat slider. Status: next priority?
3. Review and merge multi-thumb slider.
4. Review and merge range-based thermostat slider.

* [Preview of Color Viewer Slider Example | WAI-ARIA Authoring Practices 1.2](https://raw.githack.com/w3c/aria-practices/slider-color-viewer-update/examples/slider/slider-color-viewer.html)
* [Pull request for Slider color viewer update from focus group meeting results #1746](https://github.com/w3c/aria-practices/pull/1746)
* [Slider thermostat update from focus group meeting results by jongund · Pull Request #1755 · w3c/aria-practices](https://github.com/w3c/aria-practices/pull/1755)


### Disclosure navigation menu with top-level links


* This is ready to merge except for one aspect of high contrast documentation.
* [Add example of disclosure navigation with top-level links by smhigley · Pull Request #1614 · w3c/aria-practices](https://github.com/w3c/aria-practices/pull/1614)

Discuss this text;  it does not yet explain the accessibility feature, why it matters for users, and why the technique for achieving it was chosen.

>To ensure the carets that indicate the presence and state of the disclosures are reliably rendered when operating system or browser high contrast settings are enabled, visual indication of the show/hide state is created using CSS ::after  pseudo element border styles.

Compare to what we have written in the navigation menu bar for similar HCM support:

>To ensure the arrow icons used to indicate the expanded or collapsed state have sufficient contrast with the background when high contrast settings invert colors, the CSS currentColor  value for the fill  and stroke  properties of the SVG polygon  element is used to synchronize the color with text content. If specific colors are used to specify the fill  and stroke  properties, these colors will remain the same in high contrast mode, which could lead to insufficient contrast between the icon and the background or even make the icon invisible if its color matches the high contrast mode background.

### Plan file directory  treeview updates for aria-at

Prioritize next steps in [Tree and Treegrid Pattern and Examples Development Project](https://github.com/w3c/aria-practices/projects/17)

Issues to discuss:
* Consider removal of [File Directory Treeview Example Using Computed Properties | WAI-ARIA Authoring Practices 1.2](https://w3c.github.io/aria-practices/examples/treeview/treeview-1/treeview-1a.html)
* Update declared properties version to better illustrate need for declaring setsize and posinset
* [Tree View examples do not use aria-selected · Issue #666 · w3c/aria-practices](https://github.com/w3c/aria-practices/issues/666)
* [Treeview images need to be hidden from screen readers · Issue #1768 · w3c/aria-practices](https://github.com/w3c/aria-practices/issues/1768)

### Modal dialog questions


* [Question: Modal Dialog - Mouse click overlay close · Issue #1615 · w3c/aria-practices](https://github.com/w3c/aria-practices/issues/1615)
* [Modal dialog: consider allowing Tab/Shift+Tab to escape to browser chrome · Issue #1772 · w3c/aria-practices](https://github.com/w3c/aria-practices/issues/1772)


## Meeting Resources

* [Minutes for this meeting](https://www.w3.org/2021/03/02-aria-apg-minutes.html)
* [Prior Meeting (February 23) Minutes](https://www.w3.org/2021/02/23-aria-apg-minutes.html)
* [[All Meetings|Meetings]]
* [All Git Issues](https://github.com/w3c/aria-practices/issues)
* [Editor's draft on github pages](http://w3c.github.io/aria-practices/)
* [Raw.Githack view of master branch](https://raw.githack.com/w3c/aria-practices/master/aria-practices.html)
* [Current Public Working Draft on w3.org/tr](http://www.w3.org/TR/wai-aria-practices-1.1/)
* [Defects open in bugzilla](https://www.w3.org/Bugs/Public/buglist.cgi?component=Practices&list_id=45642&product=ARIA&resolution=---)

