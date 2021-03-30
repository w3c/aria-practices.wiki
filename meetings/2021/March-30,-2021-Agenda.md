
## Agenda for March 30, 2021

### Setup and review agenda

Start at 11:00 -- 5 minutes.

* Any requests for change to agenda?
* Any quick announcements?
* Next meeting: April 6,2021

### Address PR status 

Start at 11:05-- 10 minutes.

1.	Updates to existing example to restore accessibility features removed in previous (apparently unreviewed) merges and update the coding to use the new APG coding practices, including event.key instead of event.keyCode:
Updated disclosure button for FAQ and Image Description examples 
#1814 opened 19 days ago by jongund 
Updated checkbox example to restore visual keyboard focus styling feature 
#1802 opened 25 days ago by jongund 
Updated mixed checkbox example to restore visual keyboard focus styling feature 
#1801 opened 25 days ago by jongund 
 
2.	Fixes and updates to the index files:
fixed bug with indexing aria-label property 
#1709 opened on Dec 29, 2020 by jongund • Changes requested 
updated indexes to include high contrast support information 
#1607 opened on Nov 9, 2020 by jongund • Approved 
These seem to be pretty simple to merge, they have been reviewed and don’t know why they have not been merged.
NOTE: 1607 will be broken if 1709 is merged, so let’s figure out what we are doing here and get these done.
 
 
3.	It seemed there was agreement on merging the “JumpTo” feature to implement and highlight keyboard navigation in the APG examples:
Jump to main content, headings and more for the ARIA examples 
#1635 opened on Nov 23, 2020 by jongund 


### Removing the collapsible list box example

Start at 11:15 -- 10 minutes.
* [Comment](https://github.com/w3c/aria-practices/issues/657#issuecomment-564873306)

### ARIA 1.3 First Working Draft prep

Start at 11:25 -- 35 minutes.
#### ARIA Annotation

1. `aria-description` property [Issue 1822](https://github.com/w3c/aria-practices/issues/1822)

> Add discussion of `aria-description` to support https://w3c.github.io/aria/#aria-description
> Likely fits in https://w3c.github.io/aria-practices/#describing_techniques

2. `comment` role [Issue 1823](https://github.com/w3c/aria-practices/issues/1823)

> To support https://w3c.github.io/aria/#comment 
> Likely needs a little more discussion - can take content from https://github.com/aleventhal/aria-annotations

3. `Suggestion` role [Issue 1824](https://github.com/w3c/aria-practices/issues/1824)
> To support https://w3c.github.io/aria/#suggestion
> Take content from https://github.com/aleventhal/aria-annotations

4. Update `aria-details` [Issue](https://github.com/w3c/aria-practices/issues/70)

#### Add guidance to ARIA Braille properties
* [Issue 1825](https://github.com/w3c/aria-practices/issues/1825)
* Current ARIA spec reference
[braille-label](https://w3c.github.io/aria/#aria-braillelabel) and 
[aria-brailleroledescription](https://w3c.github.io/aria/#aria-brailleroledescription) 



## Meeting Resources


* [Minutes for this meeting](https://www.w3.org/2021/03/30-aria-apg-minutes.html)
* [Prior Meeting (March 16) Minutes](https://www.w3.org/2021/03/23-aria-apg-minutes.html)
* [[All Meetings|Meetings]]
* [All Git Issues](https://github.com/w3c/aria-practices/issues)
* [Editor's draft on github pages](http://w3c.github.io/aria-practices/)
* [Raw.Githack view of master branch](https://raw.githack.com/w3c/aria-practices/master/aria-practices.html)
* [Current Public Working Draft on w3.org/tr](http://www.w3.org/TR/wai-aria-practices-1.1/)
* [Defects open in bugzilla](https://www.w3.org/Bugs/Public/buglist.cgi?component=Practices&list_id=45642&product=ARIA&resolution=---)

