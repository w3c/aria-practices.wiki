# Link

**NOTE: This is a DRAFT Test Plan that is known to require revisions.**

APG: https://www.w3.org/TR/wai-aria-practices-1.1/#link
ARIA spec: https://www.w3.org/TR/wai-aria-1.1/#link

### Required test plan

Enabled link:

1. Tab to the link
2. Activate the link
    1. With [Space]
    2. With [Enter]
    3. With mouse click
3. Verify that the page location has changed
4. Verify that focus is no longer on the link

Disabled link:

1. Try to tab to the link
2. If focusable, verify that activating the link does not change the page or focus

Hidden link:

1. Verify the link is not tabbable
