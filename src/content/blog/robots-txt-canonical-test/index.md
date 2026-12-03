---
title: 'What happens when you block a page via robots.txt and add a canonical: a test'
description: >-
  I ran two scenarios to understand how Google handles a robots.txt block
  combined with a canonical tag — and the results are different depending on
  whether the page was already indexed.
pubDate: 2026-12-03
draft: true
---
I wrote this as a LinkedIn post and I got some eyebrows raised, so I decided to make the test public. Here's what I wrote:

![](../../../assets/uploads/blog/robots-txt-canonical-test/Screenshot%202026-12-03%20at%2010.58.35.png)

What happens when a page is blocked via robots.txt, but has a canonical pointing to an indexable URL? What I wrote above is only partially right: the results depend whether Google already knows the page or not.

- If the page was already indexed, Google will bypass the robots.txt and only read the final URL
- If the page is unknown to Google, it'll respect robots.txt.

\
This is not new. \

[https://webenso.com/why-doesnt-gsc-live-url-test-show-a-301-for-redirects/](https://webenso.com/why-doesnt-gsc-live-url-test-show-a-301-for-redirects/)

Here's how I ran this test

## The setup

I used two pages on my own site for this test. Both received the same treatment: blocked via `robots.txt` and given a canonical tag pointing to a separate, indexable URL.

### **Scenario One: Page is known to Google**

- Page is indexed: [https://www.guspelogia.com/product-management-principles-seo](- https://www.guspelogia.com/product-management-principles-seo)
- Later, blocked via robots.txt
- However, page has canonical to another, indexable URL - [https://www.guspelogia.com/seo-product-manager-job](- https://www.guspelogia.com/seo-product-manager-job)

### Scenario Two: Page is unknown to Google

- Page is new, not indexed: [https://www.guspelogia.com/seo-product-manager-job-2026](- https://www.guspelogia.com/seo-product-manager-job-2026)
- Later, blocked via robots.txt
- Has a canonical to another, indexable URL: [https://www.guspelogia.com/seo-product-manager-job](https://www.guspelogia.com/seo-product-manager-job)

## Scenario 1: The page was already indexed

The first page had been live and indexed by Google for years. This week, I added a disallow rule on `robots.txt` and added a canonical pointing to another page that was already indexed and ranking.

![](../../../assets/uploads/blog/robots-txt-canonical-test/Screenshot%202026-12-03%20at%2011.11.43.png)

My initial expectation was that Google would stop crawling the blocked URL and return a "blocked by robots.txt". I know Google can discover any URL blocked via robots.txt through other methods, such as external links, but I was caught on a scenario where I had to stop Google from crawling a large number of pages. I thought blocking the URLs via robots.txt would solve the issue, but when testing it, I realized I had to do more.\
\
[IMAGE PLACEHOLDER: Google Search Console coverage / inspection tool showing the page status after the block]

Google effectively ignored the `robots.txt` block and followed the canonical to the destination URL. The indexable page at the other end was already known to Google, and that seemed to be enough for it to trust the signal and act on it — even though it couldn't re-crawl the source.

This makes sense when you think about how Google treats robots.txt: it's a crawling directive, not an indexing one. Google can still *know* a page exists without being able to crawl it. When it sees a canonical pointing to a URL it already trusts, it has enough information to consolidate.

Google is looking at the final destination, and this is by design. I learned about it on this blog post a few months ago: [Why Doesn’t GSC Live URL Test Show a 301 for Redirects?](https://webenso.com/why-doesnt-gsc-live-url-test-show-a-301-for-redirects/).

## Scenario 2: The page was new, never indexed

\
After I made this post on LinkedIn, my good friend Paulo Andraus pointed that

\
The second page had never been indexed. Google had no prior knowledge of it. I applied the exact same treatment: blocked via `robots.txt`, canonical pointing to an indexable URL.

[IMAGE PLACEHOLDER: Screenshot of robots.txt block for scenario 2]

This time, the robots.txt block held. Because Google had never encountered the URL, it had no existing record of it. It hit the `robots.txt` first, saw the block, and stopped there. It never reached the canonical tag and never discovered the destination through this path.

[IMAGE PLACEHOLDER: Google Search Console showing the URL was blocked by robots.txt]

The canonical was essentially invisible. You can't follow a signal you've never seen.

## What this tells us

The two scenarios reveal something worth keeping in mind when you're trying to consolidate or clean up pages:

- **If Google already knows the page**, a `robots.txt` block alone won't remove it from the index. Adding a canonical to an indexable URL can work — Google will still follow that signal even without being able to crawl the source. But you're relying on what Google already has cached.
- **If the page is new**, `robots.txt` does exactly what you'd expect. Google never reads the canonical, never reaches the destination, and the URL stays out of the index.

The practical implication: if you're trying to consolidate old, indexed pages into a canonical, don't assume a `robots.txt` block will prevent Google from acting on the canonical. It very likely will. And if you're launching a new page that you want to keep out of the index, `robots.txt` is effective — but only because Google hasn't had a chance to learn about the page yet.

As always with Google: context matters. The same combination of signals can produce different outcomes depending on what Google already knows.
