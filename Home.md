# False Positives for Accessibility Testing Errors and Warnings

## [Lighthouse](https://developers.google.com/web/tools/lighthouse/) Audit
| Error | Reasoning |
| :---- | :-------- |
| Elements Describes Contents Well | This error won't apply when the provided `track` attribute is linked to a valid subtitle file. |
| Elements Are Well Structured | Nested lists are [valid markup](https://developer.mozilla.org/en-US/docs/Learn/HTML/Introduction_to_HTML/HTML_text_fundamentals#Nesting_lists). |

## [aXe](https://www.deque.com/products/axe/)
| Violations | Reasoning |
| :---- | :-------- |
| `<html>` element must have a lang attribute | This error is generated from the `about:blank` page in the `<iframe>` example. |
| `<ul>` and `<ol>` must only directly contain `<li>`, `<script>` or `<template>` elements | Nested lists are [valid markup](https://developer.mozilla.org/en-US/docs/Learn/HTML/Introduction_to_HTML/HTML_text_fundamentals#Nesting_lists). |
| `<video>` elements must have an audio description track | This error won't apply when the provided `track` attribute is linked to a valid subtitle file. |

| Review | Reasoning |
| :---- | :-------- |
| Elements must have sufficient color contrast | Ensure that styled HTML guarantees this. |

## [WAVE](http://wave.webaim.org/)
| Error | Reasoning |
| :---- | :-------- |
| Suspicious link text. Link text contains extraneous text or may not make sense out of context. | This is good advice. I'm going with brevity in the document for the sake of expediency, but don't do this in a production environment. |
| Redundant link. Adjacent links go to the same URL. | Links have been given a null value. This error shouldn't appear when actual link `href` values have been included. |