## Agenda for August 13, 2018

### Empty spinbutton question

* Issue 704 ([Spinbutton: What should aria-valuenow be when a user gives invalid input, when should it update?](https://github.com/w3c/aria-practices/issues/704)) raises questions about delete functions in a spinner. 
* Does an empty spinner make sense? e.g., what if you want to require user to set a value in a scenario where there is no good default choice?
* Empty spinners are not allowed because aria-valuenow is a required property.
* [Related ARIA issue 797: Make aria-valuenow supported instead of required for spinbutton role](https://github.com/w3c/aria/issues/797)
* [Spec for aria-valuenow](https://www.w3.org/TR/wai-aria-1.1/#aria-valuenow)

### aria-controls and aria-expanded on tabs

Discuss aria-controls on tabs:

* Bryan raised [Issue 459: Manual activation tabs is confusing when aria-selected alone is seperate from focus](https://github.com/w3c/aria-practices/issues/459)
* Should this drive some browser requirements to aria-controls or raise JAWS bug? See [ARIA issue 531](https://github.com/w3c/aria/issues/531)
* Matt proposing browser requirement to only expose aria-controls when target is visible.

Discuss aria-expanded on tabs:

* Should we consider using aria-expanded true to indicated current tab?
* Tabs are not toggles. An expanded tab cannot be collapsed.
* [Spec for aria-expanded](http://w3c.github.io/aria/#aria-expanded)

### Purpose and intended effect of separators in menus

* [Issue 614: Question about how role="separator" is supposed to work in Menu widgets](https://github.com/w3c/aria-practices/issues/614)
* Issue describes level of support in various AT/browser combinations.
* Raises the question of purpose; only to support reading mode/touch?
* Should separators be labeled? Or, should there only be labeling if using a group, which should be announced in forms/focus mode?

### Carousel review

* [First draft of carousel design pattern in Jon's repo](https://rawgit.com/jongund/aria-practices/carousel-pattern/aria-practices.html#carousel)
* [First cut of  image carousel example in Jon's repo](https://rawgit.com/jongund/aria-practices/carousel/examples/carousel/carousel-1/carousel.html)

### Future meetings and other business

* September 3: no meeting due to US Labor Day holiday.

## Meeting Resources

* [This meeting's minutes](https://www.w3.org/2018/08/13-aria-apg-minutes.html)
* [Prior meeting (Jly 16) minutes](https://www.w3.org/2018/07/16-aria-apg-minutes.html)
* [[All Meetings|Meetings]]
* [All Git Issues](https://github.com/w3c/aria-practices/issues)
* [Editor's draft on github pages](http://w3c.github.io/aria-practices/)
* [RawGit of master branch](https://rawgit.com/w3c/aria-practices/master/aria-practices.html)
* [Current Public Working Draft on w3.org/tr](http://www.w3.org/TR/wai-aria-practices-1.1/)
* [Defects open in bugzilla](https://www.w3.org/Bugs/Public/buglist.cgi?component=Practices&list_id=45642&product=ARIA&resolution=---)
