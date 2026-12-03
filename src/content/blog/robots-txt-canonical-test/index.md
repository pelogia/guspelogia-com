---
title: 'What happens when you block a page via robots.txt and add a canonical: a test'
description: >-
  I ran two scenarios to understand how Google handles a robots.txt block
  combined with a canonical tag — and the results are different depending on
  whether the page was already indexed.
pubDate: 2026-12-03
draft: false
---
This week I wrote a LinkedIn post asking:\
\
"What happens if a URL is 𝗯𝗹𝗼𝗰𝗸𝗲𝗱 𝘃𝗶𝗮 robots.txt 𝗯𝘂𝘁 𝗵𝗮𝘀 𝗮 𝗰𝗮𝗻𝗼𝗻𝗶𝗰𝗮𝗹 𝘁𝗼 𝗮𝗻𝗼𝘁𝗵𝗲𝗿, 𝗶𝗻𝗱𝗲𝘅𝗮𝗯𝗹𝗲 𝗨𝗥𝗟?"

I claimed that Google bypass the robots.txt and still see the canonical URL.\
\
I was wrong, but I learned something interesting on the way: **How long it takes for a robots.txt to update.**

First, I came to this scenario when I had to exclude a large number of pages from Google's index. I changed the URL structure + removed all internal links to these pages. It worked, crawled pages are decreasing in high speed. Just take that as face value, since it's not the point of this post.\
\
When the URL changed and the robots.txt was in place, I went to validate my changes, as you should always do. I added an URL to GSC Inspect URL - and Google could still index the page.

I assumed Google was looking at the final destination, as it does when pages have redirects. Instead of showing a 301, it shows a 200. You can read "[Why Doesn’t GSC Live URL Test Show a 301 for Redirects?](https://webenso.com/why-doesnt-gsc-live-url-test-show-a-301-for-redirects/)" to understand that.

Since I lot of folks were questioning my findings, I decided to put to test and document every step. First I'll show how I replicated the issue, then why, despite "proving" my findings, I was still wrong - and how I learned how long it takes for a robots.txt to update.

## Proving a point: Google ignores robots.txt if a canonical tag to an indexable URL

I picked an indexed page, blocked via `robots.txt` and added a canonical to a second, indexable URL.

The first page had been live and indexed by Google for years. This week, I added a disallow rule on `robots.txt` and added a canonical pointing to another page that was already indexed and ranking.

![](../../../assets/uploads/blog/robots-txt-canonical-test/Screenshot%202026-12-03%20at%2013.39.46.png)

My initial expectation was that Google would stop crawling the blocked URL and return a "blocked by robots.txt" message. I know Google can discover any URL blocked via robots.txt through other methods (e.g. external links) but I was caught on a scenario where I had to stop Google from crawling a large number of pages and the majority of these didn't have internal links.

\
![](../../../assets/uploads/blog/robots-txt-canonical-test/Screenshot%202026-12-03%20at%2011.36.29.png)\
*Even though this known URL had a robots.txt exclusion, GSC still rendered the page*

So I concluded: "Google effectively ignored the `robots.txt` block and followed the canonical to the destination URL". Since Inspection URL doesn't report 301s but return a 200 instead, I thought it was just a little Google quirky thing.

## Then, since Google is still crawling the blocked page, would it index changes?

Since GSC allows us to request indexing, I got curious: is Google still reading new content on this page I blocked via robots.txt? To test it, I did the most SEOy thing and updated the page title.

Shortly after, my next Inspect URL returned as "blocked by robots.txt". I was intrigued, so I did the same test again, now taking notes of timestamps. I repeated the process with a new URL:

{% table %}
- Time
- Action
- 
---
- 12h51
- Blocked on Robots.txt
- [/business-case-menu-footer](https://www.guspelogia.com/business-case-menu-footer)
---
- 12h55
- Add new canonical
- [/combining-internal-and-external-links-kpi](https://www.guspelogia.com/combining-internal-and-external-links-kpi)
---
- 13h27
- Live test on GSC, page is indexable
- 
---
- 13h31
- Updated the page title and checked again, GSC reads the new page title
- 
---
- 13h37
- Requested URL to be indexed.
- 
{% /table %}

\
![](Screenshot%202026-12-03%20at%2013.47.12.png)

Hours passed and the requested update never happened. In fact, the page got the indexed but blocked via robots.txt treatment.

## The culprit: robots.txt delayed update

A few folks mentioned on my LinkedIn post that Google caches robots.txt. So I went to test that as well - and found the real issue.\

- Pages removed from robots.txt are instantly available
- Pages added to robots.txt take some time to be blocked\

Here's how I tested it. At 20h58, I removed multiple URLs from `Disallow:`. Instantly they were all available for crawling again. At this point, I had done the same test to five different URLs.

At 21h00, I undid the changes, adding all these URLs back into `Disallow:`

https://www.guspelogia.com/seo-product-manager-job-2026
https://www.guspelogia.com/product-management-principles-seo
https://www.guspelogia.com/screaming-frog-chatgpt-paginas-relacionadas
https://www.guspelogia.com/business-case-menu-footer

Every five minutes, opened Inspect URL and Rich Results Test and kept crawling one of these URLs. Over and over again. After a full hour, they finally became blocked via robots.txt.

## Wrapping up

The two scenarios reveal something worth keeping in mind when you're trying to consolidate or clean up pages:

- Given there are different reactions to this - sometimes GSC respect robots, sometimes it doesn't - I wonder if this is a bug. Maybe GSC doesn't read robots.txt all the time? I left 40 minutes in between updating robots.txt > update canonical > check on GSC.\
- I'm still waiting to see if the page title change goes through. It didn't happen in the first 30 minutes.\
- Don't assume `robots.txt`or canonical tags will do what you expect. Test and validate. Canonicals are directives, it could even be that in some cases do accept my canonical, some don't (after all, none of these posts are really equivalent, I just went berserk to test this.\
- Indexed pages blocked by `robots.txt`will not be removed from the index, as `robots.txt`is a crawling, not indexing tool.
