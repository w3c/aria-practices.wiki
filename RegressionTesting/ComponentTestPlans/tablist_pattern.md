# Tabs

**NOTE: This is a DRAFT Test Plan that is known to require revisions.**

APG: [https://www.w3.org/TR/wai-aria-practices-1.1/#tabpanel](https://www.w3.org/TR/wai-aria-practices-1.1/#menu)
ARIA specs:

* https://www.w3.org/TR/wai-aria-1.1/#tab
* https://www.w3.org/TR/wai-aria-1.1/#tabpanel
* https://www.w3.org/TR/wai-aria-1.1/#tablist

### Required test plan

1. Tab to the first tab in the tablist
2. Press [Right arrow]
3. Check that focus has moved to the next item
4. Check if tab is selected
5. If tab not selected, activate the tab:
    1. Press [Space]
    2. Press [Enter]
6. Check that the corresponding tabpanel is showing
7. Press [Left arrow]
8. Check that focus returned to the first item
9. Press [Right arrow] until the focus moves back to the current tab
    1. Fail if focus does not wrap
10. Press [Tab]
11. Check that focus moved to the next tabbable element after the tablist
