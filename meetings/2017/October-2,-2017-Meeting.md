## Agenda for October 2, 2017

### Release 1 Publication Planning

* [Publication planning project](https://github.com/w3c/aria-practices/projects/12)
* [Current milestone](https://github.com/w3c/aria-practices/milestone/6):

1. What must be in that is not done?
2. Important things that should be in that are not done:
    * Combobox examples
    * Disclosure pattern (examples are done)
    * Feed examples
    * Listbox examples (mostly editorial cleanup)
    * Grid examples done but not fully reviewed
    * Switch?
    * Should we pull window splitter to focus on other things, or try to finish it?
    * Should we pull incomplete parts of keyboard section 4?
        - [4.2 Discernible and Predictable Keyboard Focus](http://w3c.github.io/aria-practices/#kbd_focus_discernable_predictable)
        - [4.8.1.3 Choose Where to Add Shortcuts](http://w3c.github.io/aria-practices/#kbd_shortcuts_design_where)
        - [4.8.2.1 Operating System Key Conflicts](http://w3c.github.io/aria-practices/#kbd_shortcuts_design_where)
        - [4.8.3 Exposing and Documenting Keyboard Shortcuts](http://w3c.github.io/aria-practices/#kbd_shortcuts_exposing)
    * There are internal links to section 5, [Grid and Table Properties](http://w3c.github.io/aria-practices/#gridAndTableProperties)

### Issue 413: KeyBoard navigation for xOS

[Issue 413 - KeyBoard navigation for xOS](https://github.com/w3c/aria-practices/issues/413) 
is about the following text in the introduction of the design pattern section:

> Although users of Mac OS X are familiar with using the Command key instead of the Control key, the Command key is typically reserved for desktop applications and OS-level integration. Until device and platform independence can be addressed in WAI-ARIA 2.0, the primary Control modifier key for WAI-ARIA widget interaction is specified as Control on all platforms, including Mac OS X. 

Discuss options:

1. Revise this paragraph to make it more accurate. Even in native, CMD does not correspond to Control on Windows except for in a few cases like clipboard copy and paste.
2. Remove this paragraph.
3. Remove the paragraph and add:
    A. A section to the keyboard interface section about Mac OS keys
    B. A note to the new section in each pattern where it could apply.
4. Other?

### Examples of ARIA 1.1 Combobox with Listbox Popup

* Implementation of ARIA 1.1 [Combobox with listbox popup in combo-examples-1.1 branch](https://rawgit.com/w3c/aria-practices/combo-examples-1.1/examples/combobox/aria1.1pattern/listbox-combo.html)
* [Issue 100: Develop examples of ARIA 1.1 Combobox design pattern](https://github.com/w3c/aria-practices/issues/100)

Notes and questions:
1. We've worked only on the example code; the supporting documentation is not yet started.
2. Should the different types of autocomplete all be on one page or broken out to multiple pages?
3. Open issue to discuss with browser and screen reader devs: How should labeling be done? Should we allow the textbox and popup to have distinct labels? For example, "Fruits and Vegetables" on textbox and "Suggested Fruits and Vegetables" on the popup?

## Meeting Resources

* [This Meeting's Minutes](https://www.w3.org/2017/10/02-aria-apg-minutes.html)
* [Prior Meeting (September 18) Minutes](https://www.w3.org/2017/09/18-aria-apg-minutes.html)
* [[All Meetings|Meetings]]
* [All Git Issues](https://github.com/w3c/aria-practices/issues)
* [Editor's draft on github pages](http://w3c.github.io/aria-practices/)
* [RawGit of master branch](https://rawgit.com/w3c/aria-practices/master/aria-practices.html)
* [Current Public Working Draft on w3.org/tr](http://www.w3.org/TR/wai-aria-practices-1.1/)
* [Defects open in bugzilla](https://www.w3.org/Bugs/Public/buglist.cgi?component=Practices&list_id=45642&product=ARIA&resolution=---)

