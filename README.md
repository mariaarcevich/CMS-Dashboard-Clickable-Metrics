# CMS Dashboard — Clickable Metrics

**Live:** https://mariaarcevich.github.io/CMS-Dashboard-Clickable-Metrics/

Prototype of the Liferay CMS **Dashboard › Inventory** tab where every number takes you to the list behind it, already filtered.

## What's clickable

| On the dashboard | Opens |
|---|---|
| **2 New Content Items** (Content card headline) | Contents, filtered by *Create Date: Last 7 Days* |
| **8 New Files** (Files card headline) | Files, filtered by *Create Date: Last 7 Days* |
| **N Vocabularies** | Categorization › Vocabularies, filtered by create date + asset type |
| **N Categories** | The vocabulary's category list, filtered by create date + asset type |
| **N Tags** | Categorization › Tags, filtered by create date + asset type |
| **Inventory Analysis** — any bar (track or count) | Assets › All, filtered by *Category: X* (or *No Category*) |

- Card headlines and bar counts are dark, underlined links (the whole bar is clickable); vocabulary / category / tag counts are borderless buttons.
- Counts of 0 are plain text (they would lead to an empty list).
- The period selector on each card (Last 7 / 30 / 90 Days) recalculates the numbers and the filter the links apply.
- Destination lists show the applied filters as removable labels in the results bar, with **Clear**.

Built with [Lexicon Vanilla](https://github.com/liferay-design/lexicon-vanilla) (CMS Style radii). All data is sample data.
