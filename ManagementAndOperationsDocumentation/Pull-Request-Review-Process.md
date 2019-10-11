## Overview

The types of reviews and approvals required by a request depend on the types of additions or revisions included in the pull request. Following is a description of what is covered by each review.

Editors can create a review tracker in a pull request by using the [[pull request review checklist|Pull-Request-Review-Checklist]].

<a id="editorial_review"></a>
## Editorial review

Review all prose to ensure they are:
* Clear and understandable.
* Phrasing is consistent throughout the guide.
* Accurately represent the meaning of the ARIA specification.
* Consistent with W3C and APG editorial guidelines.

<a id="functional_review"></a>
## Functional review

Exercise the example with keyboard, mouse, and touch in Chrome, Firefox, and Safari to ensure:
* Keyboard behaviors match the pattern documentation.
* Mouse and touch behaviors match expected norms.

<a id="design_review"></a>
## Visual design review

Review the visual presentation  to assess whether look and feel is similar to typical modern implementations of the widget. Allow for adjustments to accommodate accessibility requirements in cases where most modern implementations are not sufficiently accessible.

<a id="accessibility_review"></a>
## Accessibility review

* Review for compliance with applicable WCAG requirements.
* Allow for assistive technology interoperability failures where the failure is due to lack of adequate support in the browser or assistive technology.

<a id="code_review"></a>
## Code review

Review clarity of JavaScript and CSS source based on expectations defined in the [[APG Code Guide|Code-Guide]].

<a id="test_review"></a>
## Test review

Ensure AVA regression tests:

Confirm the following:
* There is a data-test-id attributes on every row of the keyboard and attribute documentation tables in the HTML file
    * if the the attribute is testable (for example, if it is implicit), then it should have `test-not-required`
* There is a test for every data-test-id.
* The test files are name correctly (prefixed by the example directory and an underscore).
* Test the behavior as documented in the tables.
* Exercise boundary conditions.
* Run successfully.

Check out the appropriate working branch locally and run `npm run regression-report`. The [regression report](https://github.com/w3c/aria-practices/wiki/Regression-Tests-for-APG-Example-Pages#test-coverage-report) will check the following:
* whether data-test-ids are missing
* whether tests are missing
* whether test files are name correctly
