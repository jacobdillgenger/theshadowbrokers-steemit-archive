<p align="center">
  <img src="assets/banner.svg" alt="The Shadow Brokers · Steemit archive" width="100%">
</p>

<p align="center">
  <b>Every post published by <a href="https://steemit.com/@theshadowbrokers">@theshadowbrokers</a> on Steemit, mirrored as Markdown with all images.</b><br>
  19 posts · 7 images · 9,781 words · 9 April 2017 → 16 October 2017
</p>

---

## About

The Shadow Brokers are the anonymous group that, starting in August 2016, published hacking tools attributed to the Equation Group. In April 2017 an account named `theshadowbrokers` appeared on the Steem blockchain and became the group's main public channel until its last post in October 2017.

This repository keeps a copy of each of those posts: one Markdown file per post, with the embedded images stored next to them, so the texts stay readable and linkable in one place.

- **Posts 01–08** are reposts of the group's earlier messages (August 2016 – January 2017), all published on Steemit on 9 April 2017.
- **Posts 09–19** were written for Steemit between 9 April 2017 and 16 October 2017.

## Posts

### Reposts of earlier messages

Published on Steemit on 9 April 2017. The third column is the date of the original message.

| # | Title | Original message | Words | Images | Votes | Comments |
|:-:|:--|:--|--:|:-:|--:|--:|
| 01 | [REPOST: TheShadowBrokers Message#1 - August 2016](posts/01-repost-theshadowbrokers-message-1-august-2016.md) | August 2016 | 775 |  | 48 | 2 |
| 02 | [REPOST: TheShadowBrokers Message#2 - September 2016](posts/02-repost-theshadowbrokers-message-2-september-2016.md) | September 2016 | 281 | 1 | 42 | 1 |
| 03 | [REPOST: TheShadowBrokers Message#3 - October 2016](posts/03-repost-theshadowbrokers-message-3-october-2016.md) | October 2016 | 1,159 |  | 45 | 1 |
| 04 | [REPOST: TheShadowBrokers Message#4 - October 2016](posts/04-repost-theshadowbrokers-message-4-october-2016.md) | October 2016 | 423 |  | 47 | 1 |
| 05 | [REPOST: TheShadowBrokers Message#5 - October 2016](posts/05-repost-theshadowbrokers-message-5-october-2016.md) | October 2016 | 657 |  | 47 | 1 |
| 06 | [REPOST: TheShadowBrokers Message#6 - December 2016](posts/06-repost-theshadowbrokers-message-6-december-2016.md) | December 2016 | 80 |  | 46 | 0 |
| 07 | [REPOST: TheShadowBrokers Message#7 - January 2017](posts/07-repost-theshadowbrokers-message-7-january-2017.md) | January 2017 | 10 | 5 | 51 | 0 |
| 08 | [REPOST: TheShadowBrokers Message#8 - January 2017](posts/08-repost-theshadowbrokers-message-8-january-2017.md) | January 2017 | 165 |  | 52 | 3 |

### Steemit posts

| # | Title | Published | Words | Images | Votes | Comments |
|:-:|:--|:--|--:|:-:|--:|--:|
| 09 | [Don’t Forget Your Base](posts/09-don-t-forget-your-base.md) | 9 Apr 2017 | 1,542 |  | 72 | 4 |
| 10 | [Grammer Critics: Information vs Knowledge](posts/10-grammer-critics-information-vs-knowledge.md) | 10 Apr 2017 | 699 |  | 73 | 5 |
| 11 | [Lost in Translation](posts/11-lost-in-translation.md) | 14 Apr 2017 | 125 |  | 456 | 80 |
| 12 | [OH LORDY! Comey Wanna Cry Edition](posts/12-oh-lordy-comey-wanna-cry-edition.md) | 16 May 2017 | 1,112 |  | 178 | 18 |
| 13 | [TheShadowBrokers Monthly Dump Service – June 2017](posts/13-theshadowbrokers-monthly-dump-service-june-2017.md) | 30 May 2017 | 444 |  | 182 | 27 |
| 14 | [TheShadowBrokers Monthly Dump Service - June 2017 Update](posts/14-theshadowbrokers-monthly-dump-service-june-2017-update.md) | 2 Jun 2017 | 236 |  | 68 | 20 |
| 15 | [TheShadowBrokers Monthly Dump Service - July 2017](posts/15-theshadowbrokers-monthly-dump-service-july-2017.md) | 28 Jun 2017 | 529 |  | 454 | 126 |
| 16 | [Response To Response To DOXing](posts/16-response-to-response-to-doxing.md) | 30 Jun 2017 | 509 |  | 71 | 9 |
| 17 | [TheShadowBrokers Monthly Dump Service - August 2017](posts/17-theshadowbrokers-monthly-dump-service-august-2017.md) | 27 Jul 2017 | 209 | 1 | 189 | 23 |
| 18 | [TheShadowBrokers Dump Service - September 2017](posts/18-theshadowbrokers-dump-service-september-2017.md) | 6 Sep 2017 | 156 |  | 103 | 28 |
| 19 | [October Price Adjustment](posts/19-october-price-adjustment.md) | 16 Oct 2017 | 670 |  | 112 | 30 |

Votes and comments are the numbers recorded on the Steem blockchain on 2026-11-27.

## Repository layout

```text
.
├── README.md
├── posts/     one Markdown file per post, numbered in order of publication
├── images/    images embedded in the posts, one folder per post
└── assets/    banner and page header of this archive
```

Each post file starts with a table of facts (publication time, link to the original, tags, Steemit statistics), followed by the text of the post and links to the previous and next post.

## How this archive was made

- **Source.** The posts were read from the Steem blockchain through the public API `api.steemit.com` (`condenser_api.get_discussions_by_blog`) on 2026-11-27.
- **Completeness.** The list was checked against the full history of the account (2,705 operations). The history contains exactly 19 top-level posts, and all 19 are here.
- **Text.** The text of every post is unchanged, including the original spelling. Two technical edits were made so the files render on GitHub the way they did on Steemit: image links point to the local copies in `images/`, and two spaces were added at the end of lines to keep the line breaks.
- **Images.** All 7 embedded images were downloaded from `steemitimages.com` and keep their original file names.

## Notes

- This is an archive of public statements, kept for research and historical reference. Hosting it is not an endorsement of its authors or their actions.
- The repository contains only the text and images of the posts. It contains no leaked files, tools or exploits.
- Links, file hashes and payment addresses inside the posts are reproduced as published. Many of the links are dead, and none of them were checked.
- The texts and images belong to their original authors.
