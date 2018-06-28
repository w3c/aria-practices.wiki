# Radio Group

**NOTE: This is a DRAFT Test Plan that is known to require revisions.**

APG: [https://www.w3.org/TR/wai-aria-practices-1.1/#radiobutton](https://www.w3.org/TR/wai-aria-practices-1.1/#menubutton)
ARIA spec:

* https://www.w3.org/TR/wai-aria-1.1/#radio
* https://www.w3.org/TR/wai-aria-1.1/#radiogroup

### Required test plan

Enabled radio group:

1. Tab to the first radio button in the radio group
2. Check that the focused element has role radio and that it is contained in or owned by an element with role radiogroup
3. Check that the radiogroup has a label and that each radio button has a label
4. If the focused radio button is checked:
    1. Make sure no other items are checked
5. If the focused radio button is not checked
    1. Make sure it is the first item in the group
    2. Press 'Space' 
    3. Verify item is now checked
6. Press [Right arrow]
7. Check that focus has moved to the next item. If focus was on the last button, focus moves to the first button
8. Check that the previous item is no longer checked, and the newly focused item is checked
9. Press [Left arrow]
10. Check that focus has moved back to the initial item
11. Check that the previous item is no longer checked, and the newly focused item is checked
12. Repeat steps 4-9 with [Down arrow] and [Up arrow]
13. Press [Tab]
14. Check that focus is no longer in the radio group
