### Initial Changes for v1.2 (pull #719)

By James Nurthen on 2018-06-19

Change title to 1.2.
Change all ARIA 1.1 references and links to 1.2

[View commit 9abf6c47](http://github.com/w3c/aria-practices/commit/9abf6c479aa5c7a4d084d263392b43380d0a3923)

### Add ARIA 1.2 IDL example for button (pull #718)

By James Nurthen on 2018-06-19

[View commit 738eaa65](http://github.com/w3c/aria-practices/commit/738eaa65000fdeaf7d2d3b25dfcccf373a29dba6)

### IDL Button Example: Correct typos in js comments

By Matt King on 2018-06-19

[View commit e83ecfdb](http://github.com/w3c/aria-practices/commit/e83ecfdbab15f3e8eec93f8154ec125b44c575e3)

### IDL Button Example: Editorial revisions

By Matt King on 2018-06-20

For issue #701:
* Revise H1 to match title
* Add link to review issue 727
* Add note stating example is based on draft spec
* Fix link text for link to js file
* Fix link text for link in footer to pattern.


[View commit e0bc7b19](http://github.com/w3c/aria-practices/commit/e0bc7b1957f5521a7ce759de60963909337b8e1c)

### First draft of structural roles guidance section for issue #700 (pull #720)

By James Nurthen on 2018-06-22

[View commit 61a8ea81](http://github.com/w3c/aria-practices/commit/61a8ea813acaf68e75220664752a0c6cd271c755)

### Structural Roles section: draft 2

By Matt King on 2018-06-22

For issue #700:
* Added explanation of implicit semantics
* Made list of circumstances for when using ARIA instead of HTML native is OK
* Added 11 missing structural roles.
* Replaced list of structural roles with table that lists HTML equivalents


[View commit 17d5f8c6](http://github.com/w3c/aria-practices/commit/17d5f8c6c94c330a6d8a5b50488a4b5cebc465b4)

### Structural Roles section: editorial revision

By Matt King on 2018-06-22

For issue #700, editorial changes to list of circumstances
where using ARIA instead of HTML is OK.


[View commit bd0bfceb](http://github.com/w3c/aria-practices/commit/bd0bfcebbae4d2e41bfcdbb053008e39d39b5788)

### Structural Roles section: Add link to review issue

By Matt King on 2018-06-25

[View commit 0b3bce42](http://github.com/w3c/aria-practices/commit/0b3bce42c31f992fe6a06d6d12f1bd69d6c7438a)

### Update acknowledgements and participants list (pull #1090)

By Matt King on 2019-07-15

[View commit 7633c5d5](http://github.com/w3c/aria-practices/commit/7633c5d5788e8ed06d76888fa70ea18cbdef1cd3)

### Carousel and Spin Button: Fix links between patterns and example pages (pull #1091)

By Matt King on 2019-07-15

* Fix link to carousel example page from pattern.
* Fix  links to carousel design pattern from example page.
* Add link to date picker spin button example page in spin button pattern

[View commit a2b8c17f](http://github.com/w3c/aria-practices/commit/a2b8c17ffdfd33124736549754787ef99030e03c)

### Date Picker Dialog: fixes bug when clicking on a disabled day (pull #1095)

By Jon Gunderson on 2019-07-19

In the calendar grid in the date picker dialog, days that are in a previous or next month can appear in the grid.
These are disabled. Clicking them generated a JS error.
This fix causes the month displayed in the grid to change to the month that includes the day clicked.

[View commit ecdb87a5](http://github.com/w3c/aria-practices/commit/ecdb87a55dceed94ce0460bafc80d99c96757f3a)

### Fix Merge Conflict & update refs

By James Nurthen on 2019-07-25

[View commit 0793c5b9](http://github.com/w3c/aria-practices/commit/0793c5b9828fe9f93e9cee87ba73223b3b6c5880)

### Regression Tests: Run only tests associated with updated example directory (pull #1100)

By Valerie Young on 2019-08-24

These changes Cut down the number of tests run on each PR.

* Tests are run by example directory, so all tests for all examples in an example directory will always be run at once.
* But if only one example directory is updated, then only the tests for that example directory will run.
* If any code in `examples/js` or `examples/css` is edited, then all tests are run.
* If `test/index.js` or any code in `test/util` is edited, then all tests are run.
* If package.json is updated, then all tests
are run.
* Changes the name format for the test files. All test files must be prepended with the directory of the example they are testing in order to easily filter tests.
* Test report will report bad test file names.
* Changes the format of the output from AVA's format to TAP.

[View commit d40a173c](http://github.com/w3c/aria-practices/commit/d40a173cae93264d3d1465ccb5ae157b1325f4fe)

### Remove Math role from Children Presentational (pull #1112)

By James Nurthen on 2019-08-24

Adjust guidance based on change in ARIA 1.2 draft; resolves #1076 .

[View commit fbe1357b](http://github.com/w3c/aria-practices/commit/fbe1357b2f38f907cbb8a344caaa0a019a2af0d4)

### Add 9 ARIA 1.2 roles to structural roles section (#1113)

By James Nurthen on 2019-08-24

To resolve #1106, add the following new 9 ARIA 1.2 roles to the structural roles section:
* associationlist 
* associationlistitemkey 
* associationlistitemvalue 
* code 
* emphasis 
* strong 
* superscript 
* subscript 
* time 

[View commit 0c02beca](http://github.com/w3c/aria-practices/commit/0c02beca3cdb2f2f6e72232d1cfb4a4b740fbaa3)

### Date Picker Dialog example: add missing tests and fix 2 bugs (pull #1141)

By Matt King on 2019-08-27

Adds missing regression tests for the date picker dialog example.

Fixes two bugs:
- The "data-date" is written as `2019-01-9` for all of the "ninth" days of the month. This was a simple off-by-one error.
- The keyboard shortcuts "PAGE UP", "PAGE DOWN", "SHIFT+PAGE UP" and "SHIFT+PAGE DOWN" didn't re-set the tab index after the calendar was update to the new month/year.

[View commit a34c63e6](http://github.com/w3c/aria-practices/commit/a34c63e6f0499d80e34cd85e34f00ebe061abc6c)

### Date Picker Dialog Example: hide dates from prior or next month (pull #1122)

By Jon Gunderson on 2019-08-28

Dates at the beginning and end of the grid that are for days in the prior or next month were displayed and disabled.
To resolve issue #1121, this commit removes those dates from the grid.
It also removes aria-selected from the button representing the date currently displayed in the edit field because aria-selected is not valid on button.

[View commit e653a7af](http://github.com/w3c/aria-practices/commit/e653a7afd9501a4649061f609dbe28e7a68f78a7)

### Structural Roles Section: Add deletion and insertion roles (pull #1140)

By James Nurthen on 2019-08-31

Resolve issue #1107 by adding insertion and deletion to the table of structural roles.

[View commit 0376e866](http://github.com/w3c/aria-practices/commit/0376e8665d6668e7693afd76dacb8c7bbaba6adc)

### Combobox Pattern: Revise Escape behavior (pull #1129)

By Matt King on 2019-08-31

For issue #1066, revises description of escape behavior.
Escape may optionally clear the text box,
but only if the popup is hidden before escape is pressed.
Previously, the pattern implied both could happen with a single press of escape, which is inconsistent with any known implementations.

[View commit 698da57b](http://github.com/w3c/aria-practices/commit/698da57bfc75845fefffd13ec01f8f01c2362257)

### Date Picker Spin Button Example: fix  query selector (pull #1153)

By Diane Ko on 2019-08-31

Resolves issue #1151. The query selector for the `spinbutton` element was incomplete, which caused it to not query properly in Safari or IE.

This fix adds in the missing characters to the query so that it queries properly.

[View commit e451c933](http://github.com/w3c/aria-practices/commit/e451c9330c2535c2a49e8a1eaadde51b50283730)

### Structural Roles Section: Add Generic Role (pull #1146)

By James Nurthen on 2019-08-31

[View commit 2d876cf0](http://github.com/w3c/aria-practices/commit/2d876cf07ba210edcba9fab1dcd9a1dc96134025)

### Button Examples (IDL Version): Clarify purpose and code for issue 727 (pull #1161)

By Carolyn MacLeod on 2019-09-27

Closes #727 by making the following changes:
* Revise introduction to clarify purpose of the example.
* Remove "similar examples" list.
* Set role and aria-pressed in init() method instead of staticly in HTML.
* add comments in JS documenting the equivalent way to code without reflection.
* Add aria-hidden and focusable==false" to the svg.

[View commit 3d83acde](http://github.com/w3c/aria-practices/commit/3d83acde4dcb9cedd787a72135911c7f07d2d579)

### Spin Button Date Picker Example: Fix incrementing and decrementing past limits (pull #1154)

By Diane Ko on 2019-09-27

Fixes the following bugs in the date picker spin button example:
1. The day would show NaN when decrementing past the min value or incrementing past the max value.
2. The year would show NaN when setting to min or max with home or end keys.
3. The year could be set beyond the min or max year by incrementing or decrementing.

[View commit 559f4737](http://github.com/w3c/aria-practices/commit/559f4737acf85007d60689994bf4ef7b797a0553)

### Tabs Example: use display: none; to hide panels (pull #1198)

By Zo├½ Bijl on 2019-10-07

[View commit 39a79fca](http://github.com/w3c/aria-practices/commit/39a79fcaac46a9135146fdc09b059e298360a4d0)

### Tabs Example: add type=button to button elements (pull #1185)

By Zo├½ Bijl on 2019-10-08

[View commit 7461a106](http://github.com/w3c/aria-practices/commit/7461a106ba021b5a4410e5b906b083d1a5e31b19)

### All Examples: Add button type to non-submit buttons (pull #1202)

By Sarah Higley on 2019-10-07

[View commit 545d8522](http://github.com/w3c/aria-practices/commit/545d85226ac700119e76634d62a76d69b0117cf6)

### README: include extra information for first timers (pull #1152)

By Diane Ko on 2019-10-08

Getting started with this repo for the first time and found that there were some instructions/information that were missing. This adds the following updates:
- Add instruction to download JDK for testing in README
- Add information to set expectations when running `npm test`

[View commit bc5b7ef6](http://github.com/w3c/aria-practices/commit/bc5b7ef61bc1013f57ec42351880054d0abe5179)

### Editorial: fix several typos in comments (#1220)

By Nick Schonning on 2019-10-23

* typo: Double word "the"

* typo: Double word "index"

* typo: Confrirm -> Confirm

* typo: canidate -> candidate


[View commit da4ba606](http://github.com/w3c/aria-practices/commit/da4ba606a2bbd472c39d0b770183a50a0bfa9d07)

### Editor Menubar Example: add named group around font style menuitemcheckboxes (pull #1160)

By Matt King on 2019-10-23

Resolves #914 with the following changes:
* Add a labeled group around the menuitemcheckboxes
* change the REL attribute to DATA-OPTION attribute
* fixed bug with bold and italic
* Update regression tests
* fixed broken test for aria-disabled

[View commit 0223ceb6](http://github.com/w3c/aria-practices/commit/0223ceb6de510d6fdfc0c3c6d8ccd45499c4af7c)

### Accessible Name Guidance Section: Add prohibited name guidance (pull #1213)

By James Nurthen on 2019-10-23

Resolve issue #1077 bby modifying the accessible name and description guidance section as follows:

* Adding a new "prohibited" value for the "Necessaty of Naming" column in the naming guidance table.
* Adding the following roles for which naming is prohibitted to the naming guidance table:
   * caption 
   * code 
   * deletion 
   * emphasis 
   * generic 
   * insertion 
   * None
   * paragraph 
   * presentation 
   * strong 
   * subscript 
   * superscript 

[View commit 514af610](http://github.com/w3c/aria-practices/commit/514af610e735956ada38ac1528dfc2b80ffc6a84)

### Add meter example for issue 1105 (pull #1190)

By JaEun Jemma Ku on 2019-10-24

Resolves #1105 by adding a CPU meter display that implements the meter pattern.

[View commit 96e5afd9](http://github.com/w3c/aria-practices/commit/96e5afd9cef30aba49172d2b1201ebccc4c2bf07)

### Accessible Naming Guidance Section: Change log and timer guidance for ARIA 1.2 (pull #1214)

By James Nurthen on 2019-10-24

Resolve #1201 by modifying naming guidance for the log and timer roles.
Previously names were required; ARIA 1.2 removed the naming requirement.
The name guidance states that a name is now discretionary.

[View commit 75320227](http://github.com/w3c/aria-practices/commit/75320227b11245d155a4172c893f8bbb78bb0f87)

### Multiple files: fix spelling errors (pull #1223)

By Nick Schonning on 2019-10-24

Fixed the following:
* typo: thre -> three
* typo: treatement -> treatment
* typo: forground -> foreground
* typo: lastt -> last
* typo: mimimum -> minimum

[View commit b18ded17](http://github.com/w3c/aria-practices/commit/b18ded17591b8be545df9ce79e06e910ad051423)

### Datepicker Example: Correct colour contrast (issue #1170)

By Zo├½ Bijl on 2019-10-25

[View commit bdc8b776](http://github.com/w3c/aria-practices/commit/bdc8b7762c107d91d60f7433bfa860a0b0340452)

### Accordion Example: Correct color contrast (pull #1200)

By Zo├½ Bijl on 2019-10-25

* Accordion Example: Correct color contrast (Issue #1132)

* Accordion Example: Correct (high) contrast issue (Issue #1132)

* Accordion Example: correct input border contrast (issue #1132)


[View commit e80972a6](http://github.com/w3c/aria-practices/commit/e80972a67a5f6297efe22874425badbc939dfb39)

### All Example pages: Change APG version from 1.1 to 1.2 (pull #1226)

By Valerie Young on 2019-10-29

Resolves #1225 with the following changes:
* Fix source formatting in a few example page title and footer nav elements
* breadcrumb example: remove reference to 1.1 in relative file path
* Change to relative url in toolbar/help.html
* Update aria practices version in example code templates
* Update every example page title and footer to 1.2

[View commit c8546fea](http://github.com/w3c/aria-practices/commit/c8546fea328e7fcc86403795147b948cd7925c60)

### Tests: Allow for tests that do not refer to example tables rows (pull #1227)

By Valerie Young on 2019-11-01

[View commit cd36b4cd](http://github.com/w3c/aria-practices/commit/cd36b4cd20e6c0a91f81bf883c439737c9fb7231)

### Add meter design pattern (pull #1189)

By Sarah Higley on 2019-11-05

Resolve issue #979 by adding a section to the design patterns for elements with the meter role.

[View commit 6ec616f9](http://github.com/w3c/aria-practices/commit/6ec616f9aafab8ac954c8c451f2789db669bc933)

### Naming and Describing Section: Add guidance for blockquote, meter and time (pull #1231)

By Simon Pieters on 2019-11-06

* Add naming guidance for blockquote, meter and time roles

Fixes #1212.

* Apply suggestions from code review

Co-Authored-By: Matt King <a11yThinker@Gmail.com>

* Change suggestion for blockquote; change time to Do Not Name

* Clarify what is not supported by ATs
Finish resolving #1077 by adding rows to the naming guidance by role table for blockquote, meter, and time.

[View commit 7cb68585](http://github.com/w3c/aria-practices/commit/7cb685851961e3311ef4d3826d7b7035ebaf7145)

### Remove excess section element added by mistake in prior commit

By Matt King on 2019-11-07

[View commit 3b71c9ae](http://github.com/w3c/aria-practices/commit/3b71c9ae2875b875ae26d91b7f2f991bde0dbbc4)

### Appendix sections: Fix indentation level in HTML source (pull #1252)

By Matt King on 2019-11-07

[View commit 2f5ae535](http://github.com/w3c/aria-practices/commit/2f5ae5359c084d78235519442a9a8c323164a326)

### Linting for build process: enable eslint no-fallthrough option (pull #1219)

By Nick Schonning on 2019-11-08

[View commit b04f43d9](http://github.com/w3c/aria-practices/commit/b04f43d9f9b3d66cdb68e84dd9f540ea9c74bd7d)

### Add example listbox with grouped options and fix 2 listbox bugs (pull #1191)

By Sarah Higley on 2019-11-07

Resolves #913 by adding example of the listbox pattern that includes options that are contained by labeled groups.
Includes regression tests for the new example.

Additionally, fixes these bugs in the behavior of options that are clicked with the mouse:
- Clicking any option below the initially visible options results in the first option being selected instead of the clicked option
- Clicking any option within the initially visible area briefly selects the first option before moving selection to the clicked option

These bugs are fixed By:
- not immediately selecting the first option when the listbox receives focus (bringing it more inline with native `<select multiple>`
- only initiating automatic listbox scroll when interacting with the keyboard

[View commit d8a61c2c](http://github.com/w3c/aria-practices/commit/d8a61c2c7f77926b5c2c929bd4f1f53ee90da8bd)

### Button Design Pattern: Editorial revision to put example links in a list

By Matt King on 2019-11-07

[View commit cc2ea168](http://github.com/w3c/aria-practices/commit/cc2ea16828b7a116904d93a46c4571e96642145a)

### ReSpec Config: Set editors draft to github.io since master now has 1.2 content

By Matt King on 2019-11-07

[View commit 280f66f9](http://github.com/w3c/aria-practices/commit/280f66f9e75b05dfda39764d53c5b3546d635f70)

### Appendix: Add change log for APG 1.2 Working Draft 3(pull #1257)

By Matt King on 2019-11-10

Adds complete change history since the first public working draft of APG 1.1.
Includes new change history section for all changes in APG 1.2 that are not in APG 1.1.

[View commit ce3fac96](http://github.com/w3c/aria-practices/commit/ce3fac96d44541193644e1cd5c40bbfa2bd51fc6)

### Menu pattern: Add statement that behavior is like native OS menus (pull #1232)

By Carolyn MacLeod on 2019-11-11

For issue #353,modify menu pattern to include:
>Menu widgets behave like native operating system menus, 
>such as the menus that pull down from the menubars commonly found at the top of many desktop application windows.

[View commit a2b4df9e](http://github.com/w3c/aria-practices/commit/a2b4df9e8c3e4e2c04ff5b12dee29fe1c2d34488)

### Tabs pattern: Add aria-orientation reference to note about arrow key behavior (pull #1193)

By Adrian Roselli on 2019-11-11

For issue 976, add a reference to aria-orientation 
in the note that describes how vertically orienting tabs changes arrow key behavior.

[View commit 2b1c5b12](http://github.com/w3c/aria-practices/commit/2b1c5b12df5c4decd3f5eda11375d7f9329ee612)

### Combobox Pattern and Examples: Convert to support draft ARIA 1.2 specification (pull #1255)

By Matt King on 2019-11-14

To resolve #1250 and resolve #1244:
1. Revise the combobox pattern to remove the ARIA 1.0 and ARIA 1.1 guidance and replace with ARIA 1.2 guidance. Keeps a note about ARIA 1.0.
2. In examples, remove ARIA 1.0 and ARIA 1.1 pattern subdirectories and examples.
3. Convert the 3 ARIA 1.0 listbox popup examples into a 1.2 example.
4. Convert the ARIA 1.1 grid popup example into a 1.2 example.
5. Revise regression tests for combobox examples to test the 1.2 versions.

[View commit 632bc8a9](http://github.com/w3c/aria-practices/commit/632bc8a9184da96a02fa76959155eee510635cc5)

### Editorial: Final prep of master for working draft publication (pull #1269)

By Matt King on 2019-11-14

* Update index of examples
* Structural roles section: Remove link to feedback issue 739 and 3 rows for association list
* Rebuild example index after merge of new combobox examples

[View commit 089638b0](http://github.com/w3c/aria-practices/commit/089638b04cca1fccdcefeac4e7497ed87d6ad8d8)

### Add ARIA 1.2 combobox changes to change log (pull #1270)

By Matt King on 2019-11-15

[View commit e40866f7](http://github.com/w3c/aria-practices/commit/e40866f7adbf79bf7aac9bd645525976abaf2bd0)

### Name and Description Guidance Section: fix capitalization typo (pull #1292)

By Sarah Higley on 2020-01-23

Co-authored-by: Matt King <a11yThinker@Gmail.com>


[View commit c59168af](http://github.com/w3c/aria-practices/commit/c59168afccb31622dc96b844da9367c366c91483)

### Tabs Pattern: Revise guidance on focusing tabpanel for issue 1164 (pull #1274)

By Jon Gunderson on 2020-01-23

Resolves #1164 by Changing the Tab key description in the keyboard subsection of the tabs pattern.
Guidance now suggests that the tabpanel should be focused unless the first element containing meaningful content in the tabpanel is focusable.

Co-authored-by: Matt King <a11yThinker@Gmail.com>


[View commit eb5bc34b](http://github.com/w3c/aria-practices/commit/eb5bc34b70dced208e5699e295cccc8794f67f87)

### Slider patterns: Provide warning about inability to operate with touch-based assistive technologies due to lack of needed APIs (pull #1186)

By Mark McCarthy on 2020-01-27

Addresses issue #1150 for the slider patterns by adding a warning.
The warning explains that widgets using the pattern are not fully operable with touch-based assistive technologies
because the needed APIs do not yet exist.

Co-authored-by: Matt King <a11yThinker@Gmail.com>
Co-authored-by: Carolyn MacLeod <Carolyn_MacLeod@ca.ibm.com>

[View commit eec5af60](http://github.com/w3c/aria-practices/commit/eec5af60833c7d488a3874af3246641f68609014)

### Listbox examples: Prevent default arrow key scroll only when moving focus in listbox (pull #1294)

By Sarah Higley on 2020-01-28

Resolves #1249 by changing up and down arrow key handling in listbox.
With this change, default scroll behavior is only prevented if focus is actually moved.
This allows the up/down arrow keys to scroll the listbox to its upper and lower bounds.

Co-authored-by: Matt King <a11yThinker@Gmail.com>

[View commit ade643aa](http://github.com/w3c/aria-practices/commit/ade643aa553859f560373a7eab3d6d95eac1127d)

### Spin Button Date Picker Example: Fix February bug (pull #1321)

By Valerie Young on 2020-02-04

This missing reference was uncovered because this test only fails in February -- for which the function getDaysInMonth had some special handling that lead to an error. Fixed it so the function doesn't error!

[View commit 7aa298f3](http://github.com/w3c/aria-practices/commit/7aa298f3a4fbaad29ca321cbffd31008e856406d)

### Landmark Examples: Correct tab panel markup for issue 1301 (pull #1303)

By Zo├½ Bijl on 2020-02-05

Resolve #1301 by:
* Correcting structure of tabs used to present content on example page explaining ARIA landmarks
* Correcting attribute in prose
* Correct ARIA sample code: had a closing main tag where it should have had closing div tag.
* Enable regression to pass by skipping it for landmark example files (examples do not include functional example code)

Co-authored-by: Matt King <a11yThinker@Gmail.com>
Co-authored-by: Valerie Young <spectranaut@gmail.com>


[View commit 44b1942a](http://github.com/w3c/aria-practices/commit/44b1942ac1e182dd54981b7ab69b90b1f0b9cf1d)

### Navigation menubar: Fix scroll-to-top problem for issue 1307 (pull #1308)

By Carolyn MacLeod on 2020-02-05

Issue #1307 reported 2 problems with the navigation menubar example.
This commit resolves the scroll to top issue by
preventing menuitem anchor elements from jumping to href="#" (i.e. top of page in Chrome) if they have a menu/submenu.

Co-authored-by: Matt King <a11yThinker@Gmail.com>

[View commit 4667318b](http://github.com/w3c/aria-practices/commit/4667318b1572a235db6166cad847c9b65e8d0863)

### Date Picker Dialog: remove mixed click and enter/space key listeners for buttons (pull #1313)

By Sarah Higley on 2020-02-05

Resolves #1311:
When using Firefox, activating a date button in the calendar grid was causing the dialog to close and re-open instead of choosing the date.
This commit resolves the issue with changes to event listeners.

Co-authored-by: Matt King <a11yThinker@Gmail.com>

[View commit d7ea4768](http://github.com/w3c/aria-practices/commit/d7ea476891c37ae38423af2d708050e3aa164e2d)

### Tree Examples: Correct result of selecting parent node (pull #1306)

By Carolyn MacLeod on 2020-02-06

Resolves #760.

The file selector tree view examples display the selected tree item in a neighboring read-only text input.
This PR changes what is displayed in the text input when a parent tree item is selected.
Previously, it displayed the parent node treeitem element, showing HTML markup for a span contained by the parent node.
Now, when a parent node is selected, it displays innerText from the span that names the parent item.
For end nodes, it continues to use inner text of the tree item node for the selected item display.

Co-authored-by: Matt King <a11yThinker@Gmail.com>

[View commit 5161cf11](http://github.com/w3c/aria-practices/commit/5161cf11a4c3e48e601cbc51b3d71e8b323e7464)

### Combobox Examples with listbox popup: Fix Escape behavior, mouse interaction, visual design, and more  (pull #1276)

By Jon Gunderson on 2020-02-14

Fixes #785, #982, #983, #988, #1261, #1265, and #1268 with the following changes:
* updated JavaScript to use single prototype
* updated escape key behavior
* removed unused files
* fixed regression issues for escape key
* updated tests for single and double escape key tests
* fixed focus bug on enter and removed use of keycode property
* fixed bug in opening list and improved property names for visual focus flags
* fixed bug in opening list with alt key pressed
* fixed bug with enter key not updating aria-expanded
* fixed bugs with down arrow
* added documentation and tests for ALT Down Arrow
* fixed some styling bugs
* Use only one SVG image to show listbox state
* updated CSS for styling listbox focus
* fixed scrolling issue in listbox
* adjusted position of svg image button
* fixed onclik bug where not selecting options when autocomplete is list or none
* updated test for autocomplete, list and none
* fixed bug with onclick behavior and documented option filtering as users type
* updated documentation about filtering of options
* Typo: character -> characters
* fixed option filter bug with autocomplete=none
* improved description of when listbox opens
* use lowercase "the" in sentence
* Minor editorial revision to alt+down in textbox keyboard table
* udpated test file to check for aria-selected on option when listbox opens
* fixed aria-selected tests
* add tests for aria-selected to key down tests
* Add aria-hidden=false and focusable=false to svg in button
* Use fewer descendant combinators in selectors
* Call function instead of setting a property on elements
* Don't call setValue() when hitting backspace, to avoid moving the cursor to the end
* Remove superfluous isPrintableCharacter() call
* Remove unused variable textContent
* Declare option outside for loop. Also use null instead of false
* Set scrollTop once
* Declare index variable in the if block
* Move isPrintableCharacter to ComboboxAutocomplete.prototype
* Add information about the id attribute for all combobox examples; fixes #785

Co-authored-by: Carolyn MacLeod <Carolyn_MacLeod@ca.ibm.com>
Co-authored-by: Matt King <a11yThinker@Gmail.com>
Co-authored-by: Valerie Young <spectranaut@gmail.com>
Co-authored-by: Simon Pieters <zcorpan@gmail.com>

[View commit 85085b24](http://github.com/w3c/aria-practices/commit/85085b244c91f64bb6d7eda1f46d62e1d1437d7a)

### All Examples: Make HTML comment text colour pass WCAG 2.1 (#1322)

By Carolyn MacLeod on 2020-02-28

Co-authored-by: Matt King <a11yThinker@Gmail.com>
Co-authored-by: Zo├½ Bijl <5457769+ZoeBijl@users.noreply.github.com>


[View commit 2fd5bf21](http://github.com/w3c/aria-practices/commit/2fd5bf21e4204192d506b73d1860bcd58cde439a)

### Listbox Design Pattern: Add link to grouped listbox example (pull #1341)

By Sarah Higley on 2020-02-28

Co-authored-by: Matt King <a11yThinker@Gmail.com>

[View commit 583e5fc1](http://github.com/w3c/aria-practices/commit/583e5fc1fbbd9c94158515d632bbbe5f3091c474)

### Combobox with list and both autocomplete: Fix issue with listbox not updating (pull #1335)

By Jon Gunderson on 2020-02-28

* fixed #1332 by adding call to filterOptions after updating filter
* added update filterOptions when ever backspace is pressed

Co-authored-by: Matt King <a11yThinker@Gmail.com>

[View commit b5430583](http://github.com/w3c/aria-practices/commit/b543058379f8180be0c76fca7b52f7fc2ec41ad8)

### Combobox examples with listbox popup: Add expanded and controls to popup control button and make visible in high contrast (pull #1336)

By Jon Gunderson on 2020-03-08

Fixes issues #1333 and #1331:
* added new name, aria-expanded, and aria-controls to popup control button.
* Added regression test for new aria properties on popup control button.
* Added documentation for attributes on popup control button.
* updated css to support Windows high contrast mode.

Co-authored-by: Matt King <a11yThinker@gmail.com>
Co-authored-by: Simon Pieters <zcorpan@gmail.com>

[View commit 941af00c](http://github.com/w3c/aria-practices/commit/941af00c0e4b53e5768bff8409157e876fab0372)

### Combobox with grid popup: Make escape key behavior consistent with pattern (pull #1334)

By Matt King on 2020-03-16

Fixes #860 and #1066:
* Revise Escape key documentation to reflect expected behavior
* updated escape key behavior to match combobox pattern
* Make escape hide the popup if it's shown, regardless of where focus is
* Update the corresponding test to no longer expect a failure (fixes #860).
* Remove comment about failing test

Co-authored-by: Jon <jongund@illinois.edu>
Co-authored-by: Simon Pieters <zcorpan@gmail.com>

[View commit aabf0400](http://github.com/w3c/aria-practices/commit/aabf0400279b8ec6caba798f3ceb39cb6ccac940)

### Listboxes with Rearrangeable Options: Add keyboard commands for multiple selection (pull #1344)

By Sarah Higley on 2020-03-31

Resolves issue #919 by adding the following commands for selecting options:
- Shift + arrow keys
- Control + Shift + home and end
- Control + A, command-a on macOS
- Shift + Click

Adds regression tests for the commands.

Co-authored-by: Matt King <a11yThinker@gmail.com>
Co-authored-by: Carolyn MacLeod <Carolyn_MacLeod@ca.ibm.com>

[View commit f84febc2](http://github.com/w3c/aria-practices/commit/f84febc25e4bf04353be69e4b05087f723619bd1)

### Add tabbed carousel example (pull #1120)

By Jon Gunderson on 2020-04-30

To resolve #955, adds an example of a carousel that uses the tabs pattern as carousel controls.

Co-authored-by: Matt King <a11yThinker@Gmail.com>
Co-authored-by: Scott Vinkle <scott.vinkle@shopify.com>
Co-authored-by: Valerie Young <valerie@bocoup.com>
Co-authored-by: Carolyn MacLeod <Carolyn_MacLeod@ca.ibm.com>
Co-authored-by: Sarah Higley <sarah.higley@microsoft.com>

[View commit b3403301](http://github.com/w3c/aria-practices/commit/b34033016728d8af8a0476b9ef1aae44f28e28ed)

### Multiple Examples: Add utils to js list (#1398)

By Matt King on 2020-05-05

Resolves issue #842 by adding examples/js/utils.js to the list of Javascript files in the source code section of the documentation for all example pages that utilize the utils.js.
* Removes utils.js from head element of example pages where it is not used.
* Adds utils.js to js dependencies list on example pages where it is used.

Co-authored-by: Valerie Young <valerie@bocoup.com>
Co-authored-by: Simon Pieters <zcorpan@gmail.com>

[View commit d06b4a56](http://github.com/w3c/aria-practices/commit/d06b4a5676ee7aaa4de1d0a429632e9c19bf3cad)

### Read Me First section: Remove statement of support for Internet Explorer (pull #1305)

By Carolyn MacLeod on 2020-05-05

Modifies the browser subsection of read me first front matter to remove IE from list of browsers where testing is done.
First step in resolution of issue #1304.

Co-authored-by: Matt King <a11yThinker@Gmail.com>

[View commit 710ee80a](http://github.com/w3c/aria-practices/commit/710ee80a7b5e9aef1f5e9c4d6872e69900235faa)

### well formedness

By Michael Cooper on 2019-11-08

[View commit 28fc04b6](http://github.com/w3c/aria-practices/commit/28fc04b6c4e30b2a29d09faaeb40b4989ba0e697)

### Multiple Examples Code Quality: Use local index variables for loops (pull #1370)

By Vadim Makeev on 2020-06-02

[View commit 81ab634c](http://github.com/w3c/aria-practices/commit/81ab634cb68642052483c109791003467d0b4bc7)

### All Examples: Add "use strict" and lint rule (pull #1416)

By Sarah Higley on 2020-06-25

* add strict mode and fix all errors
* fix linting errors
* Fix menubar
* Declare undeclared variables in tabs

Co-authored-by: Valerie Young <valerie@bocoup.com>

[View commit 2ddb55de](http://github.com/w3c/aria-practices/commit/2ddb55de98ca7317947a12ed68cdbb29b82e9564)

### utils.js: Make isFocusable return false when tabindex is positive and element is disabled (pull#1419)

By Martijn Cuppens on 2020-06-30

This change potentially effects any example that uses the isFocusable method in the shared utility scripts (examples/js/utils.js).
Fixes a bug in isFocusable where it returned true for elements with positive tabindex even when the element is disabled.

[View commit 3909695f](http://github.com/w3c/aria-practices/commit/3909695fa0f136c4b55989aef7106e1d4c044923)

### All Examples: Add browser and assistive technology  support notice (pull #1404)

By Matt King on 2020-06-30

Modifies examples/js/examples.js to add a disclosure at the top of every example page with notices regarding limitations of the example.
Reminds readers to test before using, use simple HTML where possible, and refers to the aria-at project for information about future support tables.

Co-authored-by: Zo├½ Bijl <5457769+ZoeBijl@users.noreply.github.com>
Co-authored-by: Zoe╠ê Bijl <zoe.bijl@crowdstrike.com>
Co-authored-by: Simon Pieters <zcorpan@gmail.com>
Co-authored-by: JaEun Jemma Ku <a11ydoer@gmail.com>
Co-authored-by: Valerie Young <valerie@bocoup.com>
Co-authored-by: Matt King <a11ythinker@gmail.com>

[View commit 162a945b](http://github.com/w3c/aria-practices/commit/162a945bcdae50c879e75d96c92e5d7d4948b5b9)

### Add example of select-only combobox (pull #1396)

By Sarah Higley on 2020-06-30

Resolves issue #1026 by adding a new select-only combobox example.

Co-authored-by: Valerie Young <valerie@bocoup.com>
Co-authored-by: Matt King <a11yThinker@gmail.com>
Co-authored-by: Carolyn MacLeod <Carolyn_MacLeod@ca.ibm.com>

[View commit 50750259](http://github.com/w3c/aria-practices/commit/50750259ec94396d03b7dcbbe733caccda0304bb)

### Combobox examples: Fix broken links to select-only combobox (pull #1431)

By Carolyn MacLeod on 2020-07-01

Fixes href of link to the select-only combobox example in the lists of similar examples on each of the combobox example pages.

[View commit 390302ce](http://github.com/w3c/aria-practices/commit/390302ce4c957ed8df2d1137696b564c667548ac)

### Add combobox date picker example(pull #1413)

By Matt King on 2020-07-07

Resolves #34 by adding a combobox example that opens a dialog containing a calendar grid.

Co-authored-by: Jon Gunderson <jongund@illinois.edu>
Co-authored-by: Carolyn MacLeod <Carolyn_MacLeod@ca.ibm.com>
Co-authored-by: Simon Pieters <zcorpan@gmail.com>

[View commit 33cb0ba3](http://github.com/w3c/aria-practices/commit/33cb0ba3dc00d7623dd69dda834f43fe29d380fa)

### Add guidance section for range related properties (pull #1279)

By Simon Pieters on 2020-07-07

Resolves issue #255 by adding a section 
That describes how to use aria-valuemin, aria-valuemax, aria-valuenow, and aria-valuetext.

Co-authored-by: Valerie R Young <valerie@bocoup.com>
Co-authored-by: Matt King <a11yThinker@gmail.com>
Co-authored-by: Carolyn MacLeod <Carolyn_MacLeod@ca.ibm.com>
Co-authored-by: JaEun Jemma Ku <a11ydoer@gmail.com>

[View commit 7efa6e5e](http://github.com/w3c/aria-practices/commit/7efa6e5edbc0772b2a40adb3990717dbac33b873)

### Regression Tests: Fix typos in 22 test scripts (Pull #1406)

By Haz on 2020-07-07

[View commit b3ec71e2](http://github.com/w3c/aria-practices/commit/b3ec71e2dc919eb3eb62f93576536470c718b8ef)

### respecConfig cleanup (#1410)

By Michael Cooper on 2020-07-13

from w3c/aria#1246

[View commit 4270cba6](http://github.com/w3c/aria-practices/commit/4270cba62fe738cb9662956b52c3ce869e1845ca)

### Editor Menubar Example: Improve high contrast support and refactor Javascript (pull #1356)

By Jon Gunderson on 2020-07-13

Resolves issue #1355 for the editor menubar example by:
* Simplifying the Javascript code to use a single object.
* Replace PNG files with SVG.
* Improving high contrast support
* Makes corresponding editorial revisions to documentation.
* Fixes bug with testing space key.

Co-authored-by: Sarah Higley <sarah.higley@microsoft.com>
Co-authored-by: Matt King <a11yThinker@gmail.com>
Co-authored-by: Valerie Young <valerie@bocoup.com>

[View commit c9524a53](http://github.com/w3c/aria-practices/commit/c9524a535b742eeb28769ab9dc737a0f1793275a)

### Select-only Combobox Example: Add Accessibility Features section (pull #1432)

By Carolyn MacLeod on 2020-07-14

Co-authored-by: Matt King <a11yThinker@Gmail.com>

[View commit f482257c](http://github.com/w3c/aria-practices/commit/f482257ce5269f444ae74489252f03ba30fc53f9)

### Combobox Date Picker Example: Fix 2 spelling errors (pull #1448)

By Carolyn MacLeod on 2020-07-16

- controled -> controlled
- enableing -> enabling

Co-authored-by: Matt King <a11yThinker@Gmail.com>

[View commit afafad7a](http://github.com/w3c/aria-practices/commit/afafad7a916cde9256a146f14c7c88312ebe8988)

### Navigation Menubar Example: Improve high contrast support and refactor javascript (pull #1359)

By Jon Gunderson on 2020-07-18

closes issue #1357 by making the following changes:
* Updated javascript to use a single object.
* Updated CSS and JS to improve high contrast support.

Co-authored-by: Matt King <a11yThinker@gmail.com>

[View commit eddfdee7](http://github.com/w3c/aria-practices/commit/eddfdee7ce73d79a79fa8a3c349dedd3812e8d43)

### Landmark Example pages: Make HTML techniques tab active on page load (pull #1441)

By Jon Gunderson on 2020-07-18

Resolves issue #1391 by revising the landmark region example pages to select and load the HTML techniques by default on page load.

Also corrects spelling of VoiceOver and improves alt text for some images.

Co-authored-by: Matt King <a11yThinker@Gmail.com>

[View commit 85eb8897](http://github.com/w3c/aria-practices/commit/85eb8897d81c401bdb7e194a58585814d11e4074)

### Appendix: Update indices and coverage reports (#1455)

By Matt King on 2020-07-19

* update reference tables
* Update coverage reports

[View commit bb967a6b](http://github.com/w3c/aria-practices/commit/bb967a6bfc6a81cb614dbb80c007b881a36e062c)

### Date Picker Dialog Example: Improve high contrast support and refactor javascript (pull #1362)

By Jon Gunderson on 2020-07-24

Resolves #1360 with the following changes:
* Updates Javascript to use a single object.
* Fixes space key issues in grid.
* Improves high contrast support.

Co-authored-by: Simon Pieters <zcorpan@gmail.com>
Co-authored-by: Matt King <a11yThinker@Gmail.com>

[View commit 733ceab2](http://github.com/w3c/aria-practices/commit/733ceab2d8b3689dffdc1c398f57ec19e68ef384)

### utils.js: Recognize file inputs as focusable elements (pull #1470)

By Matt King on 2020-07-28

Change utils.js method for checking element focusability to return true for file inputs.

Co-authored-by: Martijn Cuppens <martijn.cuppens@gmail.com>

[View commit 962481a9](http://github.com/w3c/aria-practices/commit/962481a9fa6df7fed9676ccac09dd8e5f08e987e)

### Carousel Pattern: Add link to tabbed carousel example page (pull #1489)

By Matt King on 2020-08-10

* Adds link to tabbed carousel from carousel design pattern
* Revises title of tab carousel example page.
* Revises link text on link to basic carousel on tabbed carousel page.

[View commit ca161ca8](http://github.com/w3c/aria-practices/commit/ca161ca8a4724608fcb28fae06c634a2430af413)

### Date Picker Dialog Example: Fix typo: enableing -> enabling (pull #1491)

By Nick Schonning on 2020-08-19

[View commit 2bc3dfa9](http://github.com/w3c/aria-practices/commit/2bc3dfa9f7e3ab17deaf250064caa1a14d2159ba)

### Menubar Examples: Fix broken links (pull #1475)

By Carolyn MacLeod on 2020-08-19

- removes ../ that is no longer needed after refactoring
- fixes 7 broken links in editor menubar example
- fixes 2 broken links in navigation menubar example

Co-authored-by: Matt King <a11yThinker@Gmail.com>

[View commit 6f4d05ba](http://github.com/w3c/aria-practices/commit/6f4d05ba639bfd3506c5127cc5cbd86edca388b4)

### Menubar Examples: Remove unused files (pull #1490)

By Matt King on 2020-08-23

Resolves #1457 with following changes:
* Remove old menubar-2 directory
* Update examples index
* Update coverage reports
* Delete menubar-2 test file
* Remove reference to deleted files

Co-authored-by: Valerie Young <valerie@bocoup.com>

[View commit 51cf5d7c](http://github.com/w3c/aria-practices/commit/51cf5d7c2ba048ce3cc31001d764d526de382441)

### Date Picker Dialog Example: Fix bug where space does not set aria-select (pull #1494)

By Jon Gunderson on 2020-09-01

When a date cell in the date grid had focus and space key was pressed, content of date input field was updated with the selected date, but aria-select was not set true on the selected date.
This commit fixes the space key behavior.

Co-authored-by: Matt King <a11yThinker@Gmail.com>

[View commit 145097bd](http://github.com/w3c/aria-practices/commit/145097bdf95d0c3c90ccb536b4f4b6c52acec584)

### Radiogroup Examples: Improve High Contrast Support and Conformance with APG Coding Practices (pull #1485)

By Jon Gunderson on 2020-09-01

Co-authored-by: Matt King <a11yThinker@gmail.com>
Co-authored-by: Valerie Young <valerie@bocoup.com>

[View commit adb0de5b](http://github.com/w3c/aria-practices/commit/adb0de5b661e95a770857eb6bca1c7f1c821ceb0)

### Date Picker Calendar Grids: Fix color contrast for selected date (pull #1479)

By Carolyn MacLeod on 2020-09-01

Resolves issue #1478 for both the date picker dialog example and the combobox date picker example 
by using dark background with white text for the selected date cell in the calendar grid.

Co-authored-by: Matt King <a11yThinker@Gmail.com>

[View commit 70c3646f](http://github.com/w3c/aria-practices/commit/70c3646fc7b149a87e130adfa5726d2d8df45899)

### carousel Example with buttons for slide control: Improve High Contrast Support and implementation of APG Programming Practices (pull #1387)

By Jon Gunderson on 2020-09-04

Updated the carousel example that uses buttons for slide control as follows:
1. Added view options equivalent to options available for the tabbed carousel example.
2. Improved color contrast support.
3. Improved keyboard focus styling.
4. Updated Javascript to conform with latest APG code style guidelines.
5. Updated documentation.

Co-authored-by: Matt King <a11yThinker@Gmail.com>
Co-authored-by: Carolyn MacLeod <Carolyn_MacLeod@ca.ibm.com>

[View commit 43e74402](http://github.com/w3c/aria-practices/commit/43e744025ebfadc79617abd0cd7423a7a8e13a38)

### Carousel Example with Tabs for Slide Control: Make JavaScript easier to understand (pull #1503)

By Jon Gunderson on 2020-09-05

This commit does not include any functional changes.
It changes things like variable names to make it easier to understand, implementing guidance from the APG code guide.
The code for this carousel now follows the same patterns as the code for the carousel with buttons for slide control.

[View commit 8bc72c95](http://github.com/w3c/aria-practices/commit/8bc72c95215f881cc2cfc995bde7ad3f6dff7c80)

### Multiple Pages: fix Broken links (pull #1535)

By Nick Schonning on 2020-09-29

* fix: Links to example CSS files
* fix: css link in mb-about.html
* fix: css link in mb-academics.html
* fix: css link in mb-admissions.html
* fix: missing hash in anchor links

[View commit b866f7cb](http://github.com/w3c/aria-practices/commit/b866f7cba69028c05ef689d11ad9fd76602ebf12)

### Fix links to Carousel Example with Buttons for Slide Control (pull #1530)

By Valerie Young on 2020-09-30

* Fix carousel-prev-next link

* Update link to carousel-2

Co-authored-by: Matt King <a11yThinker@Gmail.com>

[View commit 7c3b3cc8](http://github.com/w3c/aria-practices/commit/7c3b3cc838f286dd8b7e0797cb9e71bfef88f37d)

### Accessible Name Guidance by Role Section: change marquee name from required to discretionary (pull #1572)

By Sarah Higley on 2020-10-22

[View commit 19c745ab](http://github.com/w3c/aria-practices/commit/19c745ab9dd5e3e77d36afff848877c6b06c0114)

### fix spelling errors

By Matt King on 2020-10-22

[View commit 61cd4562](http://github.com/w3c/aria-practices/commit/61cd4562f6ac02756aaeb95ed7e7bdf7b558d17f)

### Update apg 1.2 branch with latest from master branch (pull #1579)

By Matt King on 2020-10-23

[View commit a771ba3c](http://github.com/w3c/aria-practices/commit/a771ba3c76bdfe1a917f496a6eca90bd4b5385c1)

### Revert squash of commits in pull #1579 (pull #1581)

By Matt King on 2020-10-24

This reverts commit a771ba3c76bdfe1a917f496a6eca90bd4b5385c1.

I accidentally squashed all commits in pull #1579. I intended to merge them to maintain the history of changes. This commit reverses those changes so I can instead merge them to the apg-1.2 branch.

[View commit d23f3878](http://github.com/w3c/aria-practices/commit/d23f3878e4bb736dbc14c1ea2e9c222364b0b3e8)

### Examples: Add codepen button to 6 example pages (pull #1595)

By Valerie Young on 2020-11-08

Adds open in codepen button to the following example pages:
* tabs/tabs-1/tabs.html
* tabs/tabs-2/tabs.html
* checkbox/checkbox-1/checkbox-1.html
* checkbox/checkbox-2/checkbox-2.html
* menu-button/menu-button-actions.html
* menu-button/menu-button-actions-active-descendant.html

[View commit 142864b4](http://github.com/w3c/aria-practices/commit/142864b412041e631f562979f39998c7bf527c15)

### Menu button examples: Improve High Contrast Support and consistency with APG Coding Practices (pull #1401)

By Jon Gunderson on 2020-11-10

Updated three menu button examples to:
* Improve Javascript coding; use key  rather than keyCode  in keyboard events; use a single object; use classes instead of prototypes.
* Improve high contrast support and documentation.

Co-authored-by: Valerie Young <valerie@bocoup.com>
Co-authored-by: Matt King <a11yThinker@Gmail.com>
Co-authored-by: Carolyn MacLeod <Carolyn_MacLeod@ca.ibm.com>

[View commit 243f77da](http://github.com/w3c/aria-practices/commit/243f77da92a82dffb6fa578e68359ada15201d4e)

### Pill list grid example: increase border and button color contrast for remove buttons (pull #1592)

By Fanny on 2020-11-10

Fixes #1568 

[View commit ba307f6f](http://github.com/w3c/aria-practices/commit/ba307f6fe266700d033570bd7cff22fe676b572c)

### Autocomplete and Date Picker Combobox Examples: Update to conform with latest APG coding guidelines (pull #1623)

By Jon Gunderson on 2020-11-30

* Use classes
* Name event handlers with 'on' instead of 'handle'
* Use textContent instead of innerHTML

[View commit 63a6bcc3](http://github.com/w3c/aria-practices/commit/63a6bcc323439fa3adfe74a684eec0e87550170e)

### 5 example pages: Add codepen button (#1601)

By Valerie Young on 2020-11-30

Added codepen buttons to the following examples:
* dialog-modal/dialog.html
* alert/alert.html
* dialog-modal/alertdialog.html
* radio/radio-activedescendant.html
* radio/radio.html

[View commit d012c923](http://github.com/w3c/aria-practices/commit/d012c9239e235746d8b626513a6bf6b44f1da471)

### 7 example pages: Add Open in Codepen buttons (pull #1627)

By Valerie Young on 2020-11-30

Adds an open in codepen button to the following example pages:
* slider/multithumb-slider.html
* breadcrumb/index.html
* meter/meter.html
* slider/slider-1.html
* combobox/combobox-autocomplete-none.html
* combobox/combobox-autocomplete-list.html
* combobox/combobox-autocomplete-both.html

[View commit 0ddaf82d](http://github.com/w3c/aria-practices/commit/0ddaf82d315ec5d920a9e78ec055fb3f72a5fa1e)

### Menu pattern: Document support for menubars that contain elements that are not parent menuitems(pull #1616)

By Patrick H. Lauke on 2020-12-01

This commit closes issue #1260.

It modifies the menu pattern section to cover valid scenarios where a menubar has 
top-level elements that are a menuitemcheckbox, menuitemradio, or menuitem that does not open a submenu.

Additionally, it removes a few unnecessary space characters, and changes lowercase "enter" to "Enter" in one instance.

[View commit 334b23d0](http://github.com/w3c/aria-practices/commit/334b23d022ab378146e2a0a086362057dbff9d66)

### ReadME: Fix typo - Double word 'the' (pull #1613)

By Nick Schonning on 2020-12-01

[View commit 360afb86](http://github.com/w3c/aria-practices/commit/360afb866f52ad314d201a5c4a3d336edd0c44e4)

### Spin Button Date Picker: Fix unreliable date math test (pull #1639)

By Valerie Young on 2020-12-02

* Fix unreliable date math bug
* fix: Down arrow test

When you get towards the end of the month and try to add a month, Javascript Date objects start to do unexpected things. This is causing failures in the CI for all regression tests run on November 30.

This is the issue:

```javascript
let date = new Date('10/31/2020'); 
date.setMonth(date.getMonth + 1);
```
The second line increases the date by one month, resulting in date being December 1st, 2020, because there is no November 31st.

The fix is to put the day of the month to the 1st using `date.setDate(1)` before doing any math, because all months have the 1st of the month.

Co-authored-by: Nick Schonning <nschonni@gmail.com>

[View commit 5a61dfb0](http://github.com/w3c/aria-practices/commit/5a61dfb0fd1ab7df1391a4d5294b9054e1fabf5d)

### 5 example pages: add open in codepen button(pull #1652)

By Valerie Young on 2020-12-04

Adds codepen button to the following example pages:
* slider/slider-2.html
* spinbutton/datepicker-spinbuttons.html
* listbox/listbox-scrollable.html
* table/table.html
* combobox/grid-combo.html

[View commit 7e3f2d1c](http://github.com/w3c/aria-practices/commit/7e3f2d1c68e72806ad5b59121d9923cb54b63d98)

### Slider Examples with aria-orientation and aria-valuetext: Fix CSS bug so labels have consistent appearance (pull #1593)

By Carolyn MacLeod on 2020-12-13

The Temperature label for the vertical slider in Slider Examples with aria-orientation and aria-valuetext is bold, but the labels for the text sliders (Fan and Heat/Cool) were not.
This commit adds a missing period to the css selector so all the labels are bold.

Co-authored-by: Matt King <a11yThinker@Gmail.com>

[View commit ee15d765](http://github.com/w3c/aria-practices/commit/ee15d765c804856fed314354a45ae15e15a44c1c)

### Button Examples: Add Open in Codepen and inline SVG in HTML using SVG "def"s (pull #1642)

By Valerie Young on 2020-12-12

* Add codepen to button example
* Move SVG image definitions to within the example HTML
* Mod examples.js to Remove SVG definitions from source code snippet

[View commit b034ccdf](http://github.com/w3c/aria-practices/commit/b034ccdf30de44e5b774576de9246d80cd5c7554)

### Update examples index (pull #1670)

By Matt King on 2020-12-13

[View commit d425cb56](http://github.com/w3c/aria-practices/commit/d425cb5652cd64ba122f9f8754672f5138fee0e6)

### Date Picker Dialog: Position dialog just below input field (pull #1584)

By Daniel Dafoe on 2020-12-15

[View commit 7907fea8](http://github.com/w3c/aria-practices/commit/7907fea84869347b6a585702920a9854d56953f7)

### Allow comma or semicolon at end of cspell ignore regex for css content url (#1696)

By Carolyn MacLeod on 2020-12-21

[View commit d014a4dc](http://github.com/w3c/aria-practices/commit/d014a4dcdcafcf3fcb71084466ffa12367ec0144)

### Combobox Examples: add tests for backspace pull (#1645)

By Valerie Young on 2020-12-21

Fixes #1345.

* Add regression tests: backspace for combobox-both and combobox-list
* Remove backspace from key table and fix bugs

Co-authored-by: Simon Pieters <zcorpan@gmail.com>
Co-authored-by: Matt King <a11yThinker@Gmail.com>

[View commit b9bb9ef8](http://github.com/w3c/aria-practices/commit/b9bb9ef8ea731830f6c45aa170bd7084eb032346)

### Treegrid example: Add "Open in Codepen" button (pull #1694)

By Valerie Young on 2020-12-22

* Add open in codepen button to treegrid example
* Move SVGs to inline definitions
* Treegrid: Move init file to javascript file

Co-authored-by: Matt King <a11yThinker@Gmail.com>

[View commit 7351ed17](http://github.com/w3c/aria-practices/commit/7351ed17e00654eaf9421f0fa3ede1e4898e2f0c)

### Button IDL example: Add Open in codepen button (pull #1681)

By Valerie Young on 2020-12-22

* Add codepen to button idl
* Fix button-idl test

Co-authored-by: Matt King <a11yThinker@Gmail.com>

[View commit 7d635f32](http://github.com/w3c/aria-practices/commit/7d635f32e4891577f5d71bb6a9fcd98d84f702b8)

### Toolbar Example: Set focus to button with tabindex="0" when the container is clicked  (pull #1700)

By Valerie Young on 2020-12-22

fixes #987

Co-authored-by: Carolyn MacLeod <Carolyn_MacLeod@ca.ibm.com>
Co-authored-by: Matthew Schad <matt@exactstrategy.com>
Co-authored-by: Matt King <a11yThinker@Gmail.com>
Co-authored-by: Carolyn MacLeod <Carolyn_MacLeod@ca.ibm.com>

[View commit 13ea4e33](http://github.com/w3c/aria-practices/commit/13ea4e3356e52021bc7b899865e6e556805e2ee7)

### disclosure examples: Support high contrast for graphics in Codepen by using current color in SVTG in CSS content (pull#1648)

By Valerie Young on 2020-12-22

Co-authored-by: Matt King <a11yThinker@Gmail.com>

[View commit 5d2e58c5](http://github.com/w3c/aria-practices/commit/5d2e58c597266ef15716f3e65a1ce55694c3841f)

### Link Examples: Add "Open in Codepen" button (pull #1693)

By Valerie Young on 2020-12-22

* Update link example to use SVG and inline SVG for the CSS:before example
* Update size of SVG
* Add codepen button to link example
* Update link example to use https

Co-authored-by: Matt King <a11yThinker@Gmail.com>

[View commit 2c38b7fa](http://github.com/w3c/aria-practices/commit/2c38b7fa4a4c0de6daa15985dc44f8a29e92c60a)

### Modal Dialog Pattern: Clarify initial focus and aria-describedby guidance (pull #1707)

By Patrick H. Lauke on 2020-12-30

Resolve issue #442 by:
* Revise and enhance notes about initial focus to cover structured content that is not necessarily covered by the "large enough to cause scrolling" scenario.
* Add advice about `aria-describedby` and when it's best NOT to use it (for structure-heavy dialogs)

Co-authored-by: Carolyn MacLeod <Carolyn_MacLeod@ca.ibm.com>
Co-authored-by: Matt King <a11yThinker@Gmail.com>

[View commit 90c8cde4](http://github.com/w3c/aria-practices/commit/90c8cde4dfcfb85fba423a54fa20a687ce53c108)

### Spin Button Date Picker: Align documentation with behavior and fix tests (pull #1640)

By Nick Schonning on 2021-01-09

Resolves #1426 by:
* Completing documentation of current behavior of page up and page down keys.
* Fixing bugs in tests.

Co-authored-by: Matt King <a11yThinker@Gmail.com>

[View commit ee758b39](http://github.com/w3c/aria-practices/commit/ee758b39b82aeba3d768967419c58dc0e9cb2a9b)

### Six Example pages: Add "Open in codepen" button to (pull #1683)

By Valerie Young on 2021-01-17

Adds Open in CodePen button to the following example pages:
* accordion/accordion.html
* grid/LayoutGrids.html
* menu-button/menu-button-links.html
* grid/dataGrids.html
* listbox/listbox-rearrangeable.html
* listbox/listbox-collapsible.html

[View commit aea1acc3](http://github.com/w3c/aria-practices/commit/aea1acc3fea10aef2cacd794fd9f6612b5a97580)

### Toolbar Example: Add missing keyboard tests (pull #1691)

By Valerie Young on 2021-01-18

[View commit 49964001](http://github.com/w3c/aria-practices/commit/4996400100a90886389b847f82d33c667a85bd3d)

### IDL Button example: Make browser support note more visible (pull #1705)

By Carolyn MacLeod on 2021-01-19

Resolve #1692 by:
* Make browser support note more visible by applying advisement class.
* Clarify browser support note wording.
* Move note inside example so it shows up in codepen.
* add target="_blank" to issue 1692 link in note so it opens from codepen.

Co-authored-by: Matt King <a11yThinker@gmail.com>

[View commit 11600705](http://github.com/w3c/aria-practices/commit/1160070544d6adb8b98ce2882c3636dd84a8447b)

### Navigation Treeview Example: Convert to single page example with functionality equivalent to disclosure navigation example (pull #1558)

By Jon Gunderson on 2021-01-19

Resolves issue #1526 by:
* Implementing a complete redesign of the navigation tree view example. It now mirrors the navigation menubar example.
* Removing previous treeview for links examples.

Co-authored-by: Nick Schonning <nschonni@gmail.com>
Co-authored-by: Matt King <a11yThinker@gmail.com>
Co-authored-by: Carolyn MacLeod <Carolyn_MacLeod@ca.ibm.com>
Co-authored-by: Sarah Higley <smhigley@users.noreply.github.com>

[View commit f943b4dc](http://github.com/w3c/aria-practices/commit/f943b4dc4155fd66143a262e2ace3fd0fbee71eb)

### Tree example and 2 test files: fix: JSDoc warnings (pull #1728)

By Nick Schonning on 2021-02-08

- Newline after description
- desc -> description
- obj -> object
- String -> string

[View commit 9b8908b8](http://github.com/w3c/aria-practices/commit/9b8908b8324d08c81b7dcdffd82b7797c554a796)

### Menubar Navigation Example: Make single page and improve implementation of APG coding practices (pull #1741)

By Jon Gunderson on 2021-02-09

Completes a to-do item in issue #89 with the following changes:
* Added cautionary note at top alerting users to complexity of menubar pattern and directing readers to consider disclosure pattern as an alternative.
* Activating a link now changes content on current page instead of loading a separate page; works like single-page app.
* Added landmark regions to mimic a website look and feel.
* Updated code to align with latest version of APG code guidelines.

Co-authored-by: Matt King <a11yThinker@gmail.com>

[View commit 990fc58d](http://github.com/w3c/aria-practices/commit/990fc58d50f63e7e42495c31b35d5be8b0810648)

### Editable Combobox With List Autocomplete: Remove "onBlur" events for better iOS compatibility (pull #1699)

By Valerie Young on 2021-02-20

Resolves #1619.
With VoiceOver running in iOS, moving screen reader focus moves browser focus, which of course triggers blur.
The combo text input was closing the popup when it was blurred.
Thus, VO users on iOS could not get to the popup.
This commit removes use of blur and instead uses only mouse and keyboard events to determine when to close the popup.
 
Co-authored-by: Jon Gunderson <jongund@illinois.edu>

[View commit 2a809447](http://github.com/w3c/aria-practices/commit/2a8094474f6fcc830c918d1ebdb904361c7e4cbc)

### CSS for 5 examples: Resolve Stylelint no-descending-specificity (pull #1649)

By Nick Schonning on 2021-02-21

[View commit 526aa12d](http://github.com/w3c/aria-practices/commit/526aa12d1c6440aba114e15563a7086d87c5650c)

### Color Viewer Slider: Improve high contrast support, touch AT support, and APG code quality guidelines support (#1746)

By Jon Gunderson on 2021-03-03

Makes the following changes to the color viewer slider example:
* Align with current APG code quality guidelines, including using a single object for the color viewer.
* Use SVG graphic elements instead of HTML elements for the visual rendering.
* Use currentColor  value for SVG stroke  property to support high contrast modes in operating systems.
* Use event.key  instead of event.keyCode for responding to keyboard events, which also provides support for iOS and Android screen readers.
* Updated focus styling to have a ring around the thumb.
* Use pointer  events instead of mouse  events, which provides support  for moving the slider thumb with touch.
* Added group  role and accessible name for the color viewer widget.

Co-authored-by: Matt King <a11yThinker@gmail.com>

[View commit dec293cd](http://github.com/w3c/aria-practices/commit/dec293cd4831d4cdd10d7d0de40db9794bb1cd65)

### Add example of disclosure navigation menu with top-level links (pull #1614)

By Sarah Higley on 2021-03-03

* Adds another version of the mythical university navigation that includes links for the top-level pages.
* Satisfies one of the steps in the plan for improving navigation patterns described in issue #89.

Co-authored-by: Matt King <a11yThinker@gmail.com>

[View commit a0605775](http://github.com/w3c/aria-practices/commit/a06057755aa12055db38621da2ae81ed66d5ce9c)

### Update Slider and Multi-Thumb Slider Design Pattern warnings Fix broken link to slider-color-viewer.html

By Carolyn MacLeod on 2021-03-04

[View commit 89066461](http://github.com/w3c/aria-practices/commit/89066461ced5ac8e3f09cfdbba87291e5f1ee786)

### Change color picker to color viewer.

By Carolyn MacLeod on 2021-03-05

[View commit 293d1c67](http://github.com/w3c/aria-practices/commit/293d1c67c4c7120d41ea437a0479902a90e5cf1b)

### 4 Examples: Add "Open in Codepen" button to examples that use Font Awesome for Icon (pull #1685)

By Valerie Young on 2021-05-04

1. Adds font awesome icon stylesheet to Codepen options. Now, if font awesome is used in an example going forward, the icons will appear as expected when the example is opened in codepen. 
2. Adds the Open In Codepen button to the two examples that use font awesome already: toolbar/toolbar.html and dialog-modal/datepicker-dialog.html.
3. Converts the treeview directory example to use font awesome icons for the folder and file icons and adds the "Open in Codepen" button to them: treeview/treeview-1/treeview-1a.html and treeview/treeview-1/treeview-1b.html

[View commit eb663f35](http://github.com/w3c/aria-practices/commit/eb663f3599b838b078b2490b6628b9daa4fb657a)

### Terminology Inconsitencies Fixes #1900

By James Nurthen on 2021-05-10

[View commit 08331363](http://github.com/w3c/aria-practices/commit/0833136326cedac9bd5c5318f0751eb00bff0d1f)

### Add new example of rating slider (pull #1867)

By Jon Gunderson on 2021-05-18

Adds rating slider example that:
* Uses SVG graphics elements 
* Has high contrast support 
* Implements current APG coding practices, including transition to pointer events.

Co-authored-by: Matt King <a11yThinker@gmail.com>

[View commit 35bff945](http://github.com/w3c/aria-practices/commit/35bff94513b4feb4badff48d176a4a24ee7c917e)

### Add a vertical temperature slider example (pull #1864)

By Jon Gunderson on 2021-05-23

Replacement for temperature slider that was part of previous thermostat example.
* Simplifies the example by including only one slider on the page
* Uses aria-valuetext for unit of measure
* Uses SVG graphics elements 
* Increased size of clickable area on rail to change value with pointing device 
* Improves high contrast support 
* Implements latest APG coding practices, including conversion to event.key and pointer events 

Co-authored-by: Matt King <a11yThinker@gmail.com>

[View commit 1379b722](http://github.com/w3c/aria-practices/commit/1379b72213b8e7d39b17d0b1bb5c5facb2dc97a1)

### Spin Button Example: Fix typo: fourteen -> fourteenth (pull #1839)

By Nick Schonning on 2021-05-24

Fixes #1838

[View commit 092e3e1b](http://github.com/w3c/aria-practices/commit/092e3e1bf7cbcf25acdf2bf375a970292e175a07)

### Disclosure pattern: Distinguish the widget from the control (pull #1880)

By Jonathan Neal on 2021-06-02

Revises intro of disclosure pattern to clarify that a disclosure widget has two parts, a button and section of content.

Co-authored-by: Matt King <a11yThinker@Gmail.com>

[View commit a4fddcba](http://github.com/w3c/aria-practices/commit/a4fddcba217dbae038a649d8b07e15b7ec492bc8)

### All Examples: Add JumpTo menu button to implement WCAG bypass blocks requirement (pull #1923)

By Jon Gunderson on 2021-07-17

Modifies examples.js to include script that adds a menu button to the top of every example page.
The menu supports moving focus to each landmark region and each H1 or H2 on the page.

[View commit b7383b7b](http://github.com/w3c/aria-practices/commit/b7383b7b9f7ccac7401d3a0b86beceb0ad2ce27b)

### Add Example: Media Seek Slider (pull #1863)

By Jon Gunderson on 2021-08-24

Adds a horizontal slider that illustrates:
* Appending max value to aria-valuetext  on focus, but not on change in value.
* Using SVG graphics elements
* Increased size of clickable area on rail to change value with pointing device
* High contrast support
* Latest APG coding practices, including:
   * Use of event.key.
   * Use of pointer events.
   * CSS property forced-color-adjust  to auto  on the SVG elements. 
   * Using stroke-opacity  and fill-opacity  instead of transparent  values for setting stroke and fill colors for SVG rect  to support focus ring visibility in high contrast modes.

Co-authored-by: Matt King <a11yThinker@gmail.com>

[View commit 937cfab6](http://github.com/w3c/aria-practices/commit/937cfab628be70371ceff85f2c4002710e377059)

### Multithumb Slider Example: Simplify and improve code quality (pull #1758)

By Jon Gunderson on 2021-08-24

This commit changes the multi-thumb slider to simplify the example page and improve code quality with the following changes:
1. To support high contrast, uses SVG for the slider controls.
2. Uses pointer events to add touch support.
3. Adds an accessibility feature section.
4. Updates code to implement latest APG coding practices, including using event.key , instead of event.keyCode.
6. Removes redundant flight price range multi-thumb slider.
7. Removes the use of aria-valuetext.

Co-authored-by: Matt King <a11yThinker@gmail.com>

[View commit 9e036d7f](http://github.com/w3c/aria-practices/commit/9e036d7f3a6c45a2bddbac495233e6a314f75181)

### Collapsible Listbox example: Add deprecation warning and remove inbound links to it (pull #1852)

By Sarah Higley on 2021-08-30

The select-only combobox pattern replaces the collapsable listbox pattern.
This commit:
* Removes links to collapsable listbox example page from main doc and other listbox examples.
* Adds a warning to the collapsable listbox that points to select-only combobox.
* Adds (Deprecated) to the title of the collapsable listbox example page.

Co-authored-by: Carolyn MacLeod <Carolyn_MacLeod@ca.ibm.com>
Co-authored-by: Matt King <a11yThinker@gmail.com>

[View commit f4ddc33b](http://github.com/w3c/aria-practices/commit/f4ddc33b29e47fca4046dde3f628d43ee37dc7a3)

### Radio Group Examples: Implement latest APG coding practices (pull #1878)

By Jon Gunderson on 2021-09-14

Update radio group examples:
1. Implement latest APG coding practices. 
2. Simplify CSS by using inline SVG images in the content  property. 
3. Updated accessibility documentation to include using currentColor  and forced-color-adjust  with SVG to support high contrast modes of operating systems. 

Co-authored-by: Matt King <a11yThinker@gmail.com>

[View commit 17ae4f26](http://github.com/w3c/aria-practices/commit/17ae4f2670ce0c39788301db6c418acc6b1e93d4)

### Multiple Examples: Fix blank line JSDoc lint warnings (pull #2032)

By Nick Schonning on 2021-09-18

Removes blank lines from Javascript documentation that the linter doesn't like.
Autofixed with `npm run lint:es -- --fix`

[View commit 407ca10b](http://github.com/w3c/aria-practices/commit/407ca10b1f8e93a718e549ba085ac1bb84a2c03d)

### Add switch design pattern section (pull #1891)

By Jon Gunderson on 2021-10-03

Co-authored-by: Matt King <a11yThinker@gmail.com>

[View commit 71c26504](http://github.com/w3c/aria-practices/commit/71c265040d25ce090954230d963f89cfd05ff6be)

### Accordion Example: Allow any or all sections to expand, clean up styles, implement APG code guidelines (pull #1830)

By Sarah Higley on 2021-10-03

Updates the accordion example to resolve issues #1819, #616, #304, and #1477.

Made the following Behavior changes:
* Removed optional arrow key support.
* Removed requirement forcing one section to always be expanded.
* Removed constraint limiting only one section to be expanded at a time.
* Updated tests to reflect behavior changes.
* Removed section that talked about focus styling for "enhanced keyboard interaction".
* Removed arrow key/home/end rows in example page keyboard table.
* Removed aria-disabled row in example page attributes table.

Code cleanup:
* Updated JS file to a class syntax.
* Update classnames to be lowercase.
* Fix some border-radius issues in focus styling.
* Updated example page wrapper id  attributes to match other example pages.

[View commit d0299b2e](http://github.com/w3c/aria-practices/commit/d0299b2ec3319fde58cbdcd9b0f9689081fc1129)

### Landmark Region Examples: Update related documents references to latest versions (pull #1882)

By Jon Gunderson on 2021-10-04

* Update URIs of links to related documents.
* Include latest jumpTo.js
* Update resources page.
* Add screen shot of Orca with a list of landmarks.

Co-authored-by: Matt King <a11yThinker@gmail.com>

[View commit a5c056fe](http://github.com/w3c/aria-practices/commit/a5c056fed03239405440c73372bcca3bfdd1127f)

### Add example of switch made from div element (pull #1892)

By Jon Gunderson on 2021-10-04

Co-authored-by: Michiel Bijl <Michiel@Moiety.local>
Co-authored-by: Matt King <a11yThinker@gmail.com>
Co-authored-by: Michiel Bijl <michiel.bijl@crowdstrike.com>

[View commit 594fe375](http://github.com/w3c/aria-practices/commit/594fe3758cfa9e2d7daff77c152aba56e50acd35)

### Alert example: remove non-English text from alert content" (pull #1940)

By James Scholes on 2021-10-04

[View commit c08b02bc](http://github.com/w3c/aria-practices/commit/c08b02bc40e57fcf5402add8a6fc46644147f5d9)

### Switch Example: Correct accessibility features documentation (pull #2054)

By Jon Gunderson on 2021-10-10

In accessibility features, corrected description of how state is synchronized with text representation of state.

[View commit 0a000c86](http://github.com/w3c/aria-practices/commit/0a000c86b6932c58c2474d662f9f85cb0e2010af)

### Checkbox Example (Mixed-State): Restore Focus Appearance and Update Code Style (pull #1801)

By Jon Gunderson on 2021-10-12

* Restored visual focus styling features that were mistakenly removed.
* Added documentation of accessibility features. 
* Updated JS code to use current coding practices. 
* Changed from using event.keyCode  to event.key  in event handlers. 
* Change to use SVG graphics 
* Renamed example HTML file: checkbox-mixed.html . 

Co-authored-by: Matt King <a11yThinker@gmail.com>

[View commit ee28eda9](http://github.com/w3c/aria-practices/commit/ee28eda9982d3d31e9c7d12b831de006369e6db9)

### Landmark Examples Assistive Technology page: Add information about skipto scripts (pull #2053)

By Jon Gunderson on 2021-10-16

Moves information about the SkipTo Landmarks & Headings scripts to the Assistive Technology page, since it is really an assistive technology.

[View commit 744816ac](http://github.com/w3c/aria-practices/commit/744816acec035c1f1a0ed6d40b2b70deed88ed3c)

### Checkbox Example: Restore focus styling, add accessibility features documentation, and implement current code guide practices (pull #1802)

By Jon Gunderson on 2021-10-17

*  Restored visual focus styling features that were mistakenly removed.
*  Added documentation of accessibility features.
*  Renamed example HTML file: checkbox.html  (NOTE: the mixed checkbox example will use the checkbox-mixed.html  file name).
*  Updated JS code to implement current APG coding practices.
*  Changed from using event.keyCode  to event.key  in event handlers.

Co-authored-by: Matt King <a11yThinker@gmail.com>

[View commit 45e9a6c4](http://github.com/w3c/aria-practices/commit/45e9a6c4b19ea03356a9aa1cda8c8eaaf3272015)

### allow space in isPrintableCharacter regex (#1749)

By Carolyn MacLeod on 2021-10-18

[View commit 8e9e8099](http://github.com/w3c/aria-practices/commit/8e9e809982e60658d40608b60eefd0dd6cd0936d)

### add missing role none to li in editor menubar example (#1806)

By Carolyn MacLeod on 2021-10-20

[View commit 0972a83b](http://github.com/w3c/aria-practices/commit/0972a83b5fdb70ed03543a290a8397bc0e9877ea)

### Add Switch Example using HTML button Element (pull #1893)

By Jon Gunderson on 2021-10-29

Co-authored-by: Matt King <a11yThinker@gmail.com>

[View commit 533328e1](http://github.com/w3c/aria-practices/commit/533328e192a7eae9cfc8a7fe2e1c62915e88709d)

### Merge pull request #2033 from WilcoFiers/patch-2

By Wilco Fiers on 2021-10-29

[View commit c9ecd4a6](http://github.com/w3c/aria-practices/commit/c9ecd4a6c883d86f3a67e703f33281f55a536eb3)

### Merge pull request #2062 from jesdaigle/remove-IE-support

By Jes Daigle on 2021-10-29

* remove IE references

* Remove try/catch for constructible events

* Remove unneeded reference to Firefox

Co-authored-by: Simon Pieters <zcorpan@gmail.com>

[View commit b62ebaf0](http://github.com/w3c/aria-practices/commit/b62ebaf077da0f1504356f54a30b25db0433005f)

### Switch Example using HTML Button: Replace SingleQuotes with Doublequotes for attribute values (pull #2076)

By Nick Schonning on 2021-10-31

Bring inline with new HTML lint rules.

[View commit 15fcc41e](http://github.com/w3c/aria-practices/commit/15fcc41eb7313eefe6f7a20a7651eadc82a6b010)

### Combobox Examples with listbox popups: scroll item referenced by aria-activedescendant into view (pull #2055)

By Jon Gunderson on 2021-10-31

* If pressing arrow keys moves focus to an item that is not visible, scroll the item into view.
* Add accessibility features documentation.

Co-authored-by: Matt King <a11yThinker@gmail.com>

[View commit a10518ce](http://github.com/w3c/aria-practices/commit/a10518cea38eb3477ad41d1036480b2ad2cf05db)

### disclosure navigation Example: Add "Open in CodePen" button (pull #1651)

By Valerie Young on 2021-10-31

Co-authored-by: Valerie Young <valerie@bocoup.com>

[View commit e250d12f](http://github.com/w3c/aria-practices/commit/e250d12fcc0316029e2127ec0a7a56fa5929a143)

### Combobox examples with list popups: Fix missing closing LI in accessibility features section (pull #2079)

By Nick Schonning on 2021-10-31

[View commit 7e997a0f](http://github.com/w3c/aria-practices/commit/7e997a0f21fc4294468cba379097028dbb428043)

### Add Sortable table example (pull #2046)

By Jon Gunderson on 2021-10-31

Adds example of a simple HTML table that includes buttons for sorting in some of the column headers and illustrates implementation of aria--sort.

Co-authored-by: Matt King <a11yThinker@gmail.com>

[View commit 9352378d](http://github.com/w3c/aria-practices/commit/9352378d4c709c4d361e960a49f092278a9198e8)

### Radio Example: Add scroll-to feature using aria-activedescendant (#2056)

By Jon Gunderson on 2021-11-02

* updated reference table

* added the scrollto feature to the radio button option

[View commit 3873e42a](http://github.com/w3c/aria-practices/commit/3873e42a4447fb2d0c8a9f9061bf605e33869c24)

### Select-Only Combobox Example: Add scroll into view feature (#2074)

By Jon Gunderson on 2021-11-02

* updated reference table

* updated the example to scroll the element referenced by aria-activedescendat into view

* updated documentation

[View commit b41f8977](http://github.com/w3c/aria-practices/commit/b41f8977fb3144fdb56a0f50571be463b4dea156)

### Grid Combobox Example: Add scroll into view feature (#2075)

By Jon Gunderson on 2021-11-02

* updated reference table

* Added scrollto features for grid-combo

* fixed linking bug

[View commit 2e58ff97](http://github.com/w3c/aria-practices/commit/2e58ff97b6d9d930c6d513a08c9f8fe2f30cef57)

### Landmarks Example: Update link to the "SkipTo Landmark and Headings" Chrome extension (#2085)

By Jon Gunderson on 2021-11-02

* updated reference table

* updated out dated link

[View commit 2afb4536](http://github.com/w3c/aria-practices/commit/2afb45369bccbdfd39422381dc6873b2575b1698)

### Combobox Autocomplete Example: Use pointer events instead of mouse events (#2086)

By Jon Gunderson on 2021-11-02

* updated reference table

* changed mouse events to pointer events

[View commit 40f96936](http://github.com/w3c/aria-practices/commit/40f969368fadd9a6358e3f1b915a2a251988ce2b)

### Comment out a test in menu-button_links.js (#1938)

By Simon Pieters on 2021-11-02

See #1937

[View commit 19f44829](http://github.com/w3c/aria-practices/commit/19f44829ca41cdb2ecc8ce45e957a61f6df955df)

### Disclosure examples for FAQ and image description: Update accessibility features documentation and implement coding practices in latest code guide (pull #1814)

By Jon Gunderson on 2021-11-07

* Added accessibility features documentation for high contrast support.
* Renamed image description HTML file and updated references.
* Updated JS code to implement latest practices from APG 
* Improved JS comments.

Co-authored-by: Matt King <a11yThinker@gmail.com>

[View commit b0c809bd](http://github.com/w3c/aria-practices/commit/b0c809bd85076e6511b43456ddb587b7aa0f4c93)

### Add switch example using HTML checkbox input (pull #1895)

By Jon Gunderson on 2021-11-10

* Added switch example using input[type=checkbox]
* Updated accessibility documentation

[View commit fcaaba23](http://github.com/w3c/aria-practices/commit/fcaaba2326ab43928843731d9983198d8fb17782)

### satisfy html linter

By Matt King on 2021-11-10

[View commit b4a02a1d](http://github.com/w3c/aria-practices/commit/b4a02a1dafc3331d97edc080d092c4c7edea9aa0)

### Add example of a radio group that implements a 5-star rating input (pull #1870)

By Jon Gunderson on 2021-11-10

This example is intended to show an alternative way of implementing the rating input that is also implemented with a slider.
The slider allows for half stars whereas the radio is only five options.

Co-authored-by: Matt King <a11yThinker@gmail.com>

[View commit fc85cba3](http://github.com/w3c/aria-practices/commit/fc85cba3ab95fe5c73367ab835c7eecc6aed1127)

### Switch example using checkbox: Remove browser prefixes from CSS and fix stylelint errors (pull #2125)

By Nick Schonning on 2021-11-13

[View commit 7a8a0fc8](http://github.com/w3c/aria-practices/commit/7a8a0fc8b58117200f3849dce0c6d54c56bc6049)

### Feed Example Display Page: Change h2 to h1 (pull #2120)

By Wilco Fiers on 2021-11-14

[View commit 742e1ca5](http://github.com/w3c/aria-practices/commit/742e1ca54c3d177eedd9cba22e5839f3a3449d50)

### Listbox Examples: Correct skipped heading level issue; change some h4 to h3. (pull #2119)

By Wilco Fiers on 2021-11-14

[View commit 5a9891f4](http://github.com/w3c/aria-practices/commit/5a9891f41a386b09bb175af486314e5c8e87bf08)
