# Menu

**NOTE: This is a DRAFT Test Plan that is known to require revisions.**

APG: https://www.w3.org/TR/wai-aria-practices-1.1/#menu
ARIA specs:

* https://www.w3.org/TR/wai-aria-1.1/#menu
* https://www.w3.org/TR/wai-aria-1.1/#menuitem
* https://www.w3.org/TR/wai-aria-1.1/#menuitemcheckbox
* https://www.w3.org/TR/wai-aria-1.1/#menuitemradio



### Required test plan

Note: For this version, this test assumes no child submenus present

Menu with menu button:

1. Tab to and activate the menu button
    1. If visually persistant menubar, tab to the first item in the menubar
2. Check that first item is a menuitem type:
    1. menuitem
    2. menuitemcheckbox
    3. menuitemradio
3. Press [Down arrow]
4. Check focus has moved to the next item
5. Press [Up arrow]
6. Check that focus has returned to the first item
7. Press [Up arrow]
8. Check that focus has either remained on the first item, or that focus has wrapped to the last item
9. If focus wrapped, press [Down arrow]; check that focus returned to the first item
10. Repeat steps 4-10 with [Right arrow] and [Left arrow] instead of [Up arrow] and [Down arrow]
11. If focus wrapping not implemented:
    1. Press [End]
    2. Check that focus moved to the last item in the menu
    3. Press [Home]
    4. Check that focus moved to the first item in the menu
12. Activate the focused menu item (should be the first item)
    1. If item is a menuitem:
        1. Press [Enter]
            1. Check that menu has closed
        2. Press [Space]
            1. Check that the menu has closed
    2. If item is a menuitemcheckbox or menuitemradio
        1. Press [Enter]
            1. Check that the menu was closed
        2. Press [Space]
            1. Check that the item is checked
13. Return focus to the menu, if not still open
14. Press [Tab]
15. Check that focus has moved to the next element in tab sequence, and that the menu has closed

### Optional Test plan

Printable character traversal:

1. Press a printable character
2. If an item starting with that character exists, check that focus has moved to the next item whose label begins with that printable character
3. If no item starting with that character exists, check that focus has remained on the current item



