---
title: 'What happens when you block a page via robots.txt and add a canonical: a test'
description: 'I ran two scenarios to understand how Google handles a robots.txt block combined with a canonical tag — and the results are different depending on whether the page was already indexed.'
pubDate: 2026-12-03
draft: true
---

There's a common assumption that blocking a URL via robots.txt is a clean way to remove it from Google's index. But what happens when you combine that block with a canonical tag pointing to another indexable URL? I ran a test to find out — and the results depend heavily on one thing: whether Google already knows the page or not.

Here's what I did and what I found.

## The setup

I used two pages on my own site for this test. Both received the same treatment: blocked via `robots.txt` and given a canonical tag pointing to a separate, indexable URL.

The difference was their history with Google.

## Scenario 1: The page was already indexed

The first page had been live and indexed by Google for a while. I blocked it via `robots.txt` and added a canonical pointing to another page that was already indexed and ranking.

[IMAGE PLACEHOLDER: Screenshot of robots.txt block for scenario 1]

My expectation was that Google would stop crawling the blocked URL and eventually drop it from the index. That's not what happened.

[IMAGE PLACEHOLDER: Google Search Console coverage / inspection tool showing the page status after the block]

Google effectively ignored the `robots.txt` block and followed the canonical to the destination URL. The indexable page at the other end was already known to Google, and that seemed to be enough for it to trust the signal and act on it — even though it couldn't re-crawl the source.

This makes sense when you think about how Google treats robots.txt: it's a crawling directive, not an indexing one. Google can still *know* a page exists without being able to crawl it. When it sees a canonical pointing to a URL it already trusts, it has enough information to consolidate.

## Scenario 2: The page was new, never indexed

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
