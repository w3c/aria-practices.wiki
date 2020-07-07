## Agenda for July 7, 2020

### Setup and review agenda

Start at 11:00 -- 4 minutes.

### Future meeting agendas

Start at 11:04 -- 1 minute

* Next meeting: July 21, 2020
* Any topic requests for future agendas?
* Priorities: [[APG 1.2 Release 1 Plan |APG-1.2-Release-1-Plan]]

### Finalizing Combobox Date Picker

[PR 1413](https://github.com/w3c/aria-practices/pull/1413)

#### Use of fontawesome

Start at 11:05 -- 10 minutes

The date picker combobox head includes:

```
<link rel="stylesheet" href="https://use.fontawesome.com/releases/v5.1.0/css/all.css" integrity="sha384-lKuwvrZot6UHsBSfcMvOkWwlCMgc0TaWr+30HWe3a4ltaBwTZhyTEggF5tJv8tbt" crossorigin="anonymous">
```

* Is the external link necessary/desirable?
* Is this necessary for codepen to work?
* If so, this will need to be referenced in the source code section

#### Behavior of space in calendar

Start at 11:15 -- 5 minutes

* Specified behavior is to change selection state of focused cell, which also updates combobox value.
* Different from Enter because does not also activate OK
* Should Space andEnter be same?
* Bug to fix if not: Carolyn observed default is not prevented so also causes browser scroll

#### Final approving reviews

Start at 11:20 -- 5 minutes

* Ready to merge?
* Last call for blocking issues
* Need approving reviews from assigned reviewers

### Range properties guidance section

Start at 11:25 -- 10 minutes

* [PR 1279 - Guidelines for range related properties](https://github.com/w3c/aria-practices/pull/1279)
* All issues addressed; awaiting final approval from reviewers who requested changes.

### Prioritize other  open pull request 

Start at 11:35 -- 25 minutes

* [Open pull requests sorted by updated date descending](https://github.com/w3c/aria-practices/pulls?q=is%3Apr+is%3Aopen++sort%3Aupdated-desc)

## Meeting Resources

* [Minutes for this meeting](https://www.w3.org/2020/07/07-aria-apg-minutes.html)
* [Prior Meeting (June 16) Minutes](https://www.w3.org/2020/06/16-aria-apg-minutes.html)
* [[All Meetings|Meetings]]
* [All Git Issues](https://github.com/w3c/aria-practices/issues)
* [Editor's draft on github pages](http://w3c.github.io/aria-practices/)
* [Raw.Githack view of master branch](https://raw.githack.com/w3c/aria-practices/master/aria-practices.html)
* [Current Public Working Draft on w3.org/tr](http://www.w3.org/TR/wai-aria-practices-1.1/)
* [Defects open in bugzilla](https://www.w3.org/Bugs/Public/buglist.cgi?component=Practices&list_id=45642&product=ARIA&resolution=---)

