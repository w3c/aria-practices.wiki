# Dialog (Modal)

**NOTE: This is a DRAFT Test Plan that is known to require revisions.**

APG: [https://www.w3.org/TR/wai-aria-practices-1.1/#dialog_modal](https://www.w3.org/TR/wai-aria-practices-1.1/#menubutton)
ARIA spec:

* https://www.w3.org/TR/wai-aria-1.1/#dialog
* https://www.w3.org/TR/wai-aria-1.1/#alertdialog

### Required test plan

1. Open the dialog (tab to activating button and press it)
2. Check that focus is in the dialog
3. Check that the dialog has a label
4. Press [Shift + Tab]
5. Check that focused item is in the dialog
6. Press [Tab]
7. Check that the focused item is in the dialog
8. Press [Esc]
9. Check that dialog was closed and that focus is returned to the triggering element
    1. [nb] In some rare cases, focus will be moved to a element that is intended to receive focus after the dialog closes. In these cases, verify that focus is moved to this element. The test author must account for this special case.
