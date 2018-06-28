# Button

**NOTE: This is a DRAFT Test Plan that is known to require revisions.**

APG: https://www.w3.org/TR/wai-aria-practices-1.1/#button
ARIA spec: https://www.w3.org/TR/wai-aria-1.1/#button

### Required test plan

Enabled button:

1. Tab to the button
2. Check initial props on the button
    1. Disabled
    2. Pressed
    3. Expanded
3. Activate the button (except if disabled)
    1. With [Space]
    2. With [Enter]
    3. With mouse click
4. Check focus
    1. If focus is on the button, check for one of the following:
        1. The button's label has changed
        2. The button's aria-pressed state has been toggled
        3. The button's aria-expanded state has been toggled
    2. If focus has changed, check for the following:
        1. If a dialog was opened, pressing [Esc] returns focus to the button
        2. If the context changed (ex moving to the next step in a wizard or adding a new item), the focus should have moved to the starting point for that action. Focus should not be lost. 


Disabled button:

1. Try to tab to the button. If not tabbable, pass test. If it is tabbable, continue:
2. Activate the button
    1. With [Space]
    2. With [Enter]
    3. With mouse click
3. Check that the focus is still on the button (or that it was not focusable)
4. Check that the button's label has stayed the same
5. Check that the aria-pressed state has stayed the same

Hidden button:

1. Try to tab to the button. You should not be able to tab to it. 
