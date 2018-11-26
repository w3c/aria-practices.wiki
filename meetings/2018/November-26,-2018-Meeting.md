## Agenda for November 12, 2018

### Branch management

Here's an overview of our latest branch management strategy.

As long as we are publishing two versions of APG, one for ARIA 1.2 and one for ARIA 1.1, we will use the following branch management strategy. Down the road, we may want to take a different approach to ARIA.next content. The two versions is primarily because the APG is in catch-up mode ... we are actively developing new content for both versions of ARIA. When there is little or no new content being developed for the current version of ARIA, things get simpler.

* 4 protected branches: gh-pages, master, apg-1.1, apg-1.2
* master is "forever" content; gets merged to both 1.1 and 1.2.
* Commits merged to master from feature branches are **ALWAYS** squashed with commit written in descriptive format designed for change history.
* We **NEVER cherry-pick**  into apg-1.1 or apg-1.2 from master -- only merge.
* By avoiding cherry-pick, we can compare branches accurately and create accurate change logs.

### Release 3 pull request discussion


### Issue triage

* Triage 5 newest issues
* Triaged issues have:
    * One of the labels that indicates type of issue: bug, enhancement, editorial, documentation, maintenance
    * One of the labels that indicates part of APG: code example, pattern, guidance
    * A milestone indicating target resolution date
    * If related to a pattern or code example, it is assigned to a project.
* [Unlabeled issues](https://github.com/w3c/aria-practices/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aopen+no%3Alabel)

### Future meetings and other business

* 

## Meeting Resources

* [This meeting's minutes](https://www.w3.org/2018/11/05-aria-apg-minutes.html)
* [Prior meeting (October 15) minutes](https://www.w3.org/2018/10/15-aria-apg-minutes.html)
* [[All Meetings|Meetings]]
* [All Git Issues](https://github.com/w3c/aria-practices/issues)
* [Editor's draft on github pages](http://w3c.github.io/aria-practices/)
* [RawGit of master branch](https://rawgit.com/w3c/aria-practices/master/aria-practices.html)
* [Current Public Working Draft on w3.org/tr](http://www.w3.org/TR/wai-aria-practices-1.1/)
* [Defects open in bugzilla](https://www.w3.org/Bugs/Public/buglist.cgi?component=Practices&list_id=45642&product=ARIA&resolution=---)
