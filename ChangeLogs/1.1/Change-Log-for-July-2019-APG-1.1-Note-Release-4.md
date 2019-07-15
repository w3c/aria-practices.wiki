## fix broken links reported by link checker (pull #984)

By Michael Cooper on Wed Feb 6 15:32:54 2019 -0500

[View commit e040bfd4](http://github.com/w3c/aria-practices/commit/e040bfd4980e47f52b7274e828d1142bfeb444dd)

## TRAVIS-CI update from aria-common

By michael-n-cooper on Tue Feb 12 18:07:22 2019 +0000

[View commit 707163fc](http://github.com/w3c/aria-practices/commit/707163fca801a2ce60c2d18d8e9b8e5326df40a0)

## Travis CI: Enable deploy to continue when tests we consider informational fail (pull #993)

By Evan Yamanishi on Wed Feb 27 03:10:56 2019 -0500

To address issue #992, In .travis.yml:
* add initial allow_failures flag and apply it to regression test coverage report job.
* only set environment variables where necessary.
* reorganize jobs for readability.


[View commit 089049b9](http://github.com/w3c/aria-practices/commit/089049b9e8378063549fe7e3ab4973c24b6861c5)

## typo fix for Sri's last name

By JaEun Jemma Ku on Thu Feb 28 09:13:35 2019 -0600

[View commit 30d55ebc](http://github.com/w3c/aria-practices/commit/30d55ebc3788ba572cc0aff0eeb8b3a589cf3c59)

## Chan → Zoë

By Zoë Bijl on Tue Mar 19 12:06:58 2019 -0700

[View commit 8a0f79f5](http://github.com/w3c/aria-practices/commit/8a0f79f56cf5aa14cb383ea763833fdbb29d36f6)

## TRAVIS-CI update from aria-common

By michael-n-cooper on Wed Mar 20 16:51:39 2019 +0000

[View commit d532b322](http://github.com/w3c/aria-practices/commit/d532b322c23fa17d3767476bbe6b140c27b694c9)

## TRAVIS-CI update from aria-common

By michael-n-cooper on Thu Apr 18 22:25:15 2019 +0000

[View commit cac5fe06](http://github.com/w3c/aria-practices/commit/cac5fe06ed65ec594623e1ac7a4dc8d1737af53a)

## TRAVIS-CI update from aria-common

By michael-n-cooper on Tue Apr 23 17:19:25 2019 +0000

[View commit d991750f](http://github.com/w3c/aria-practices/commit/d991750fa9c47a5c38b89b313e93a54c36485df1)

## TRAVIS-CI update from aria-common

By michael-n-cooper on Thu May 2 17:48:19 2019 +0000

[View commit fe9a10f5](http://github.com/w3c/aria-practices/commit/fe9a10f52dcebc56fd923c669a6210f68919f97e)

## TRAVIS-CI update from aria-common

By michael-n-cooper on Wed May 22 20:00:30 2019 +0000

[View commit 22acf2b6](http://github.com/w3c/aria-practices/commit/22acf2b6e0275ff1bca830a45979590753a15e02)

## Packages: updates geckodriver and lint-staged (#1039)

By Matt King on Sun Jun 9 22:45:55 2019 -0700

Ran npm install and packages were updated.
modified package.json:
* "geckodriver": "^1.11.0" changed to "geckodriver": "^1.16.2",
* "lint-staged": "^8.1.0" changed to "lint-staged": "^8.1.6",

This also created system-generated changes in package-lock.json.

[View commit 8bfd5bc3](http://github.com/w3c/aria-practices/commit/8bfd5bc33e6ec00edadf7b4d5c105b1f84bfc817)

## Acknowledgements appendix: fix typo (pull #1022)

By Nick Schonning on Wed Jun 19 20:48:16 2019 -0400

fix: Schonni -> Schonning

[View commit 02861b86](http://github.com/w3c/aria-practices/commit/02861b8617c338a24cf5c7ff9c959c4674c2cefd)

## Menubar Regression Tests: Make previously failing test as passing (pull #1056)

By Valerie Young on Fri Jun 28 11:17:52 2019 -0400

Due to issue #906, a menubar test had been marked as failing. Removes call to failing so this test will now run.

[View commit 9fdf312c](http://github.com/w3c/aria-practices/commit/9fdf312cf723cf12788808f3551c58e6d7a8ec37)

## Add section on accessible names and descriptions (pull #994)

By Simon Pieters on Fri Jun 28 18:48:51 2019 +0200

Addresses issues #70 and #74 by adding section 5: - providing accessible names and descriptions.

[View commit 37da361d](http://github.com/w3c/aria-practices/commit/37da361dee75ba56a48dbf40c6354cf29158960e)

## TRAVIS-CI update from aria-common

By michael-n-cooper on Fri Jun 28 19:59:41 2019 +0000

[View commit 745105f0](http://github.com/w3c/aria-practices/commit/745105f06df6c2ed6ea5c371450c5545f1e19a1d)

## Naming and describing section: Remove bibliography reference (pull#1059)

By Matt King on Sat Jun 29 16:58:07 2019 -0700

PR #994 included changes to common/biblio.js that should not have been merged
because that file is maintained outside the aria-practices repository.
The change was addition of a reference to an external site.
This commit removes the common/biblio.js changes and the reference to them.

[View commit bf220754](http://github.com/w3c/aria-practices/commit/bf220754faecffb96ed0dd528237220016aab1ac)

## aria-practices.html and example pages: Cleanup typos (pull #1048)

By Nick Schonning on Mon Jul 1 15:04:19 2019 -0400

Fix:
* typo: parrent -> parent
* typo: Tempature -> Temperature
* typo: atribute -> attribute
* typo: arbetrary -> arbitrary
* typo: monspace -> monospace
* typo: maxmimum -> maximum
* typo: Conversly -> Conversely
* typo: horzontal -> horizontal
* typo: tfooter -> tfoot
* typo: Indicies -> Indices


[View commit 25eb6c89](http://github.com/w3c/aria-practices/commit/25eb6c891e640e32111f1341d9b62a9a1453fe50)

## Chore: Change HTML5 references to HTML (pull #1058)

By James Nurthen on Mon Jul 1 15:02:25 2019 -0700

Resolves #1020:

- Changes all HTML5 References to HTML
- Changes reference in Landmark examples to WHATWG HTML spec
- Modify Header of references section from "Related W3C Documents" to "Related Documents"
- Adds References to [[SVG2]], [[HTML]] and [[HTML-ARIA]] so these appear correctly in the references section

[View commit ee13f155](http://github.com/w3c/aria-practices/commit/ee13f155c26dac4a2a9765af1876b401df33d1f1)

## Editor Menubar Example: Remove `rel` from `<ul>` and `<li>` elements (pull #1032)

By Carolyn MacLeod on Mon Jul 1 19:34:15 2019 -0400

Modifies examples/menubar/menubar-2/menubar-2.html for issue #822:
* Removes rel attributes from ul/li elements.
* Adds a data attribute named data-option for the metadata previously specified in rel.

[View commit eab169c1](http://github.com/w3c/aria-practices/commit/eab169c1965a5bb7242e719c53677818fe1cae90)

## Build Process: Skip regression tests in some cases (pull #1067)

By Valerie Young on Fri Jul 5 14:07:48 2019 -0400

travis will now check to make sure an example file (under the
examples/ directory) or test file (under the test/ directory)
has been edited before running AVA regression tests.

[View commit c241f63d](http://github.com/w3c/aria-practices/commit/c241f63d8098e9e1d88be92ce28881db7dea7a42)

## Regression Testing: ignore examples/index.html in coverage report (pull #1065)

By Valerie Young on Fri Jul 5 15:20:41 2019 -0400

The coverage report helps ensure we have tests for all examples.
There are no examples to test in this file so ignore it.

[View commit d94c8806](http://github.com/w3c/aria-practices/commit/d94c88060cde005db3cf8ecd8f82486ba85c1731)

## Radio Group with Active Descendant Example: Remove unused keycodes and fix linting issues (pull #1064)

By Jon Gunderson on Fri Jul 5 15:45:37 2019 -0500

[View commit c51978de](http://github.com/w3c/aria-practices/commit/c51978def83a09e99f77ba5fe86842c5e7d93055)

## chore: Unignore "rel" linting (#1061)

By Nick Schonning on Fri Jul 5 17:50:35 2019 -0400

Resolves #822 now that #1032 is also merged.


[View commit 24001b9a](http://github.com/w3c/aria-practices/commit/24001b9aec6f7f0d84de67c7fdbc6c3f440f6a63)

## Tabs Example: Fix spelling in JS comments (pull #997)

By Vishal Narkhede on Sat Jul 6 01:28:42 2019 +0200

Corrected spelling in comments in examples/tabs/tabs-2/js/tabs.js.


[View commit c4f4d9f9](http://github.com/w3c/aria-practices/commit/c4f4d9f932e9f66b6738db429304540130d3f62e)

## Add disclosure menu example for issue 1028 (pull #1070)

By Sarah Higley on Wed Jul 10 15:21:08 2019 -0700

To resolve issue #1028, adds a disclosure pattern example that illustrates a simple site navigation bar with dropdowns.
The navigation bar is a  set of disclosure buttons that show and hide dropdown lists of links.

[View commit 0a22d101](http://github.com/w3c/aria-practices/commit/0a22d101d1fbe72b993b432a930af781d79b486f)

## Toolbar Example: Add missing tooltips for issue 986 (pull #1069)

By Jon Gunderson on Wed Jul 10 19:28:22 2019 -0500

To resolve issue #986, changes the toolbar example so that icons have labels that popup on hover or focus.

[View commit 19f3cdf3](http://github.com/w3c/aria-practices/commit/19f3cdf381ad1fde67bbbaf32a52cd6d482166bf)

## Naming and Describing Section: Revisions to address feedback in issue 1050 (pull #1062)

By Matt King on Wed Jul 10 21:16:39 2019 -0700

* Fallback naming guidance section: reference cardinal rule 4 to avoid it.
* Naming Rule 3: Remove mention of alt attribute: Per feedback from @LJWatson in issue #1050, revises rule 3 to remove mention of alt.
* Adds sentence refering readers to the naming techniques for specific advantages of using HTML features instead of ARIA.
* Fix formatting and bugs in code snippets reported in #1060.
* Intro: most fundamental and important -> most important
* Minor editorial change to section: How Are Name and Description Strings Derived?
* Intro paragraph: additional editorial simplification based on feedback from @LJWatson in issue #1050.
* Clarify language describing when captions become descriptions: to resolve feedback from @jessebeach in issue #1050. Modified language in sections 5.3.2.6 Naming Tables and Figures with Captions  and  section 5.4.1.3 Describing Tables and Figures with Captions.
* Provide richer description of screen reader behavior in section 5.1 per feedback from @jongund in issue #1050.
* Remove aria-details guidance, which will be addressed in the future by issue #70. 

[View commit fb18db7f](http://github.com/w3c/aria-practices/commit/fb18db7f19cbfa77e7ce3063e96829d4bbf68e87)

## Image Carousel Example: Use buttons for controls and make rotation control always visible (pull #1018)

By Jon Gunderson on Thu Jul 11 02:09:54 2019 -0500

Resolves issue #1007 by:
* making the stop/start rotation button always visible.
* Using button elements instead of links for the next and previous slide controls.

Also:
* Allows user to change between 2 view options: one with controls and captions overlayed on the images and one with them outside the image frames.
* Improves documentation in the accessibility features section.
* Adds regression tests.

[View commit 0ba3c1c2](http://github.com/w3c/aria-practices/commit/0ba3c1c20a1bc37f40f62d0f6f7e31362e814e61)

## Add datepicker based on dialog pattern for issue 1046 (pull #1054)

By Jon Gunderson on Thu Jul 11 13:17:45 2019 -0500

To resolve issue #1046, adds a modal dialog example that implements a date picker.
The modal dialog includes a calendar grid that implements the grid pattern.

[View commit c55e152e](http://github.com/w3c/aria-practices/commit/c55e152e781897672da427dd7079c30ad4bc3b25)

## Date picker dialog example: Fix aria-selected bug -- issue 1072 (pull #1074)

By Valerie Young on Fri Jul 12 16:53:46 2019 -0400

Resolves issue #1072 so behaves correctly if the first day of the month is typed into the textbox and then the choose date button is pressed.

[View commit 8fdc63f4](http://github.com/w3c/aria-practices/commit/8fdc63f425f4ac18570ee279800dfb3b0f1a101d)

## Build Script for Index of Examples: Revise coding approach (pull #1078)

By Valerie Young on Fri Jul 12 18:52:01 2019 -0400

* chore: Add ESLint for reference-table
* chore: Minor whitespace in reference-tables.template
* chore: Initial node-ify for reference-tables.js
* chore: Variable naming and whitespace
* chore: Use glob for file matching
* chore: Use Object.getOwnPropertyNames for array sort
* chore: Update output variable name
* chore: Use cheerio for HTML replacement
* Run example index file on new master
* Regen package-lock.json

[View commit 342e70e1](http://github.com/w3c/aria-practices/commit/342e70e1f11782c4d9841906aacb0fb907b8b497)

## Add date picker spin button example for issue 125 (pull #1053)

By Jon Gunderson on Fri Jul 12 23:55:00 2019 -0500

To resolve issue #125, add an example that uses the spin button pattern to create a date picker.

[View commit 8a3fea18](http://github.com/w3c/aria-practices/commit/8a3fea18fbcb8429615d90028e34f7c83b065acb)

## Editorial: Remove outdated links to feedback issues (pull #1080)

By Matt King on Fri Jul 12 23:15:46 2019 -0700

* Remove link to feedback issue from treegrid pattern
* Remove link to feedback issue from Collapsible Dropdown Listbox Example
* Remove link to feedback issue from Example Listboxes with Rearrangeable Options page
* Remove link to feedback issue from navigation menubar example page
* Remove link to feedback issue from editor menubar example
* Remove link to feedback issue from Table Example page
* Remove link to feedback issue from Navigation Treeview Example Using Computed Properties page
* Remove link to feedback issue from Navigation Treeview Example Using Declared Properties page

[View commit ea5f0c10](http://github.com/w3c/aria-practices/commit/ea5f0c10b52b75a5b9e5681a2339dc51591b5f43)

## Accessible Name Guidance by Role Table: Advise that empty cells are represented by empty names (pull #1081)

By Matt King on Sat Jul 13 00:29:49 2019 -0700

* Add note to cell and gridcell guidance explaining that an empty name represents and empty cell.
* Add thead and tbody elements to name guidance by role table.

[View commit 37ec3a91](http://github.com/w3c/aria-practices/commit/37ec3a91827f2aab63b4ca04734e220071f7e628)

## Update index of examples (pull #1083)

By Matt King on Sat Jul 13 15:37:41 2019 -0700

[View commit 0d2eea65](http://github.com/w3c/aria-practices/commit/0d2eea651fdc3dd14a299d1622410a7fe7529d49)

## Script for building index of examples: Add missing roles (pull #1084)

By Jon Gunderson on Sun Jul 14 01:55:33 2019 -0500

* added missing roles to reference table script'

* fixed misspelled statsu role'
Adds 5 roles to the list of roles and updates the index of examples.

[View commit 1bf0520e](http://github.com/w3c/aria-practices/commit/1bf0520e8128f469ddcd8f1f0202795adf62f89e)

## Date Picker fixed bug with rendering the grid of dates for a year and month (#1082)

By Jon Gunderson on Sun Jul 14 03:44:32 2019 -0500

[View commit e8099cad](http://github.com/w3c/aria-practices/commit/e8099cad7ba555fb835cf2f9ea84cb4c10993f20)
