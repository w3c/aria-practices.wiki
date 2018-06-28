# Menu Button

**NOTE: This is a DRAFT Test Plan that is known to require revisions.**

APG: https://www.w3.org/TR/wai-aria-practices-1.1/#menubutton
ARIA spec: https://www.w3.org/TR/wai-aria-1.1/#button

### Required test plan

Enabled button:

1. Tab to the button
2. Check initial props on the button
    1. Disabled
    2. Expanded
    3. HasPopup; should be either 'menu' or 'true'
3. Activate the button (except if disabled)
    1. With [Space]
    2. With [Enter]
    3. With mouse click
    4. With Up/Down Arrow
4. Check focus
    1. Focus should be on the first menu item (or last if up arrow was pressed)
5. See Menu test plan
6. Press [Esc]
7. Verify focus returned to the button

