# Checkbox

**NOTE: This is a DRAFT Test Plan that is known to require revisions.**

APG: [https://www.w3.org/TR/wai-aria-practices-1.1/#checkbox](https://www.w3.org/TR/wai-aria-practices-1.1/#link)
ARIA spec: [https://www.w3.org/TR/wai-aria-1.1/#checkbox](https://www.w3.org/TR/wai-aria-1.1/#link)

### Required test plan

Enabled:

1. Tab to the checkbox
2. Verify the checkbox has a label
3. Check initial checked state
4. Activate the checkbox
    1. With [Space]
    2. With mouse click
5. Verify that checked state has changed

Disabled:

1. Try to tab to the link
2. If focusable, verify that activating the link does not change the page or focus
