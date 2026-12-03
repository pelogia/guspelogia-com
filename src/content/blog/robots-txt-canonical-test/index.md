---
title: How long it takes for a robots.txt to update GSC Inspect URL results?
description: >-
  I ran two scenarios to understand how Google handles a robots.txt block
  combined with a canonical tag — and the results are different depending on
  whether the page was already indexed.
pubDate: 2026-12-03
draft: false
---
This week I wrote a LinkedIn post asking: "What happens if a URL is blocked via robots.txt but has a canonical to another, indexable URL?"

I claimed that Google bypass the robots.txt and still see the canonical URL. I was wrong (below I explain why), but I learned something interesting on the way: **How long it takes for a robots.txt to update GSC Inspect URL results.**

First, I came to this scenario when I had to exclude a large number of pages from Google's index. I changed the URL structure + removed all internal links to these pages. It worked, crawled pages are decreasing in high speed. Just take that as face value (you might have a different strategy for this).\
\
When the URL changed and the robots.txt was in place, I went to validate my changes, as you should always do. I added an URL to GSC Inspect URL - and Google could still index the page. I tested multiple URLs, same thing happened.

I assumed Google was looking at the final destination only, as it does when pages have redirects. Instead of showing a 301, it shows a 200. You can read "[Why Doesn’t GSC Live URL Test Show a 301 for Redirects?](https://webenso.com/why-doesnt-gsc-live-url-test-show-a-301-for-redirects/)" to understand that.

Since I lot of folks were questioning my findings, I decided to put to test and document every step. First I'll show how I replicated the issue, then why, despite "proving" my findings, I was still wrong - and how I learned how long it takes for a robots.txt to update.\
\
I also need to credit [Abhishek Shukla](https://www.linkedin.com/in/abkseo1/), [Dave Smart](https://www.linkedin.com/in/davewsmart/) and [Paulo Andraus](https://www.pandraus.com/) for their insights and questions [on my original LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7533840010194608128/) post, helping me investigate it further.\

*Short in time? [Go to the last header for real finding](#the-culprit-robotstxt-delayed-update) (or take 10 minutes to read my journey).*

## Proving a point: Google ignores robots.txt if a canonical tag to an indexable URL

I picked an indexed page, blocked via `robots.txt` and added a canonical to a second, indexable URL.

The first page had been live and indexed by Google for years. This week, I added a disallow rule on `robots.txt` and added a canonical pointing to another page that was already indexed and ranking.

![](../../../assets/uploads/blog/robots-txt-canonical-test/Screenshot%202026-12-03%20at%2023.32.03.png)

My initial expectation was that Google would stop crawling the blocked URL and return a "blocked by robots.txt" message. I know Google can discover any URL blocked via robots.txt through other methods (e.g. external links) but I was caught on a scenario where I had to stop Google from crawling a large number of pages and the majority of these didn't have internal links.

\
![](../../../assets/uploads/blog/robots-txt-canonical-test/Screenshot%202026-12-03%20at%2011.36.29.png)\
*Even though this known URL had a robots.txt exclusion, GSC still rendered the page*

So I concluded: "Google effectively ignored the `robots.txt` block and followed the canonical to the destination URL". Since Inspection URL doesn't report 301s but return a 200 instead, I thought it was just a little Google quirky thing.

## Then, since Google is still crawling the blocked page, would it index changes?

Since GSC allows us to request indexing, I got a tad more curious: is Google still reading new content on this page I blocked via robots.txt? To test it, I did the most SEOy thing and updated the page title.

Shortly after, my next Inspect URL returned as "blocked by robots.txt". I was intrigued. So I did the same test again, now taking notes of timestamps. I repeated the process with a new URL:

{% table %}
- Time
- Action
---
- 12h51
- Blocked /business-case-menu-footer on Robots.txt
---
- 12h55
- Added a new canonical (/combining-internal-and-external-links-kpi) to the page above
---
- 13h27
- Live test on GSC, page is indexable
---
- 13h31
- Updated the page title and checked again, GSC reads the new page title
---
- 13h37
- Requested URL to be indexed.
{% /table %}

\
\*Ps: I know these URLs are not valid canonicals of each other, I just wanted to validate my test. I fixed the original URLs on this case, so I couldn't change again just for testing purposes. *\
Hours passed and the requested update never happened. In fact, the page got the indexed but blocked via robots.txt treatment.

![](../../../assets/uploads/blog/robots-txt-canonical-test/Screenshot%202026-12-03%20at%2023.01.21.png)

## The culprit: robots.txt delayed update

A few folks mentioned on my LinkedIn post that Google caches `robots.txt`. So I went to test that as well - and found the real issue.

- Pages removed from robots.txt are instantly available
- Pages added to robots.txt take some time to be blocked

Here's how I tested it. At 20h58, I removed multiple URLs from `Disallow:`. Instantly they were all available for crawling again. At this point, I had done the same test to five different URLs.

At 21h00, I undid the changes, adding all these URLs back into `Disallow:`

https://www.guspelogia.com/seo-product-manager-job-2026
https://www.guspelogia.com/product-management-principles-seo
https://www.guspelogia.com/screaming-frog-chatgpt-paginas-relacionadas
https://www.guspelogia.com/business-case-menu-footer

Every five minutes, opened Inspect URL and Rich Results Test and kept crawling one of these URLs. Over and over again. **After a one hour and three minutes, they finally became blocked via robots.txt.**

This happened despite GSC registering the new robots.txt version just a minute after it was updated. I also only learned today that GSC keeps a record `robots.txt` update.\
\
![](../../../assets/uploads/blog/robots-txt-canonical-test/Screenshot%202026-12-03%20at%2021.04.58.png)

To allow pages back on Google's index, the solution was instant. To remove them, took an hour. Any action I'd taken in between - including changing canonicals and doing a Inspect URL Live Test - would be accepted on GSC, but have no real effect.\
\
I jumped the gun, tried to test too early (while robots.txt wasn't telling me truth) and reached the wrong conclusion.
