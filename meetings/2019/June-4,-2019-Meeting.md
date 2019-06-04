## Agenda for June 4, 2019

Setup and review agenda -- 5 minutes.

### Values of haspopup other than true for ARIA 1.0 comboboxes

Start at 11:05 -- 10 minutes

* [Issue 1025: Allow 1.1 values for aria-haspopup in 1.0 pattern](https://github.com/w3c/aria-practices/issues/1025)
* Discuss ramifications.

### Draft aria-labelledby guidance

Start at 11:15 -- 15 minutes

* [Preview of aria-labelledby section in labeling and describing branch](https://raw.githack.com/w3c/aria-practices/zcorpan/labelling-describing/aria-practices.html#naming_with_aria-labelledby)
* We will discuss guidance and warnings for aria-label and aria-labelledby.
* They currently do not reflect limitations on references to explicitly vs implicitly hidden content; perhaps an ARIA spec discussion?
* Currently they do not accurately reflect caviots provided by Bryan.
    1.	The aria-labelledby referrals can only be followed once, and not on any subsequent elements if encountered there such as by chaining aria-labelledby attributes together on different elements. Only the first will be followed and no others.
    2.	You cannot nest aria-labelledby references, where you have aria-labelledby on the root node as well as on a child node of the root node. In this last case, only the root node will be traversed and none of the child nodes will be parsed.
    3.	Any node that is parsed in the tree as a child or owned element via aria-owns, or as part of an aria-labelledby or aria-describedby traversal, can only be processed once and will be ignored by any other references to itself later by any other attribute or process during this computation. This prevents infinite loops from occurring. So, only the first instance of this node will be processed when encountered in the order of the naming computation, and not by any others after that.

### Guidance on Composing Effective and User-friendly Accessible Names

Start at 11:30 -- 10 minutes.

* [Preview link for naming effectively section](https://raw.githack.com/w3c/aria-practices/zcorpan/labelling-describing/aria-practices.html#naming_effectively)
* Discuss main points and solicit PR comments.

### Naming Guidance by Role

Start at 11:40 -- 5 minutes

* [Preview link of naming guidance by role section in labeling and describing branch](https://raw.githack.com/w3c/aria-practices/zcorpan/labelling-describing/aria-practices.html#naming_role_guidance)
* Review rows up through contentinfo

### Rationale behind children presentational not being true on menuitem

Start at 11:45 - 10 minutes

* [Issue 989: Navigation Menu Button: menuitem role automatically hides semantics?](https://github.com/w3c/aria-practices/issues/989)
* Is it because of child menu elements?
* Didn't we changed APG examples to have submenus as siblings because it isn't clear spec supports submenus as children?

### Issue triage

(If there is any time remaining)

* Triage open issues missing labels
* Triaged issues have:
    * One of the labels that indicates type of issue: bug, enhancement, editorial, documentation, maintenance
    * One of the labels that indicates part of APG: code example, pattern, guidance
    * A milestone indicating target resolution date
    * If related to a pattern or code example, it is assigned to a project.
* [Unlabeled issues needing triage](https://github.com/w3c/aria-practices/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aopen+no%3Alabel)

### Future meetings and other business

Start at 11:55 -- 5 minutes.

* Discuss topics for [[next meeting on June 11|June-11,-2019-Meeting]]
* Meet June 18? Matt unable to attend due to M-Enabling Conference.
* Other business for future agendas?

## Meeting Resources

* [Prior meeting (May 28) minutes](https://www.w3.org/2019/05/28-aria-apg-minutes.html)
* [[All Meetings|Meetings]]
* [All Git Issues](https://github.com/w3c/aria-practices/issues)
* [Editor's draft on github pages](http://w3c.github.io/aria-practices/)
* [Raw.Githack view of master branch](https://raw.githack.com/w3c/aria-practices/master/aria-practices.html)
* [Current Public Working Draft on w3.org/tr](http://www.w3.org/TR/wai-aria-practices-1.1/)
* [Defects open in bugzilla](https://www.w3.org/Bugs/Public/buglist.cgi?component=Practices&list_id=45642&product=ARIA&resolution=---)

