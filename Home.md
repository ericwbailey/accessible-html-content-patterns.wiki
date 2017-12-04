# Accessibility Testing Warnings and Errors

## DevTools Audit
| Error | Reasoning |
| :---- | :-------- |
| [Warning] role=main should only appear on significant elements | `role="main"` is applied to the sole `<main>` element on the page.  |
| [Warning] The purpose of each link should be clear from the link text | This is good advice. I'm going with brevity in the document for the sake of expediency, but don't do this in a production environment. | 
| [Warning] These elements are focusable but either invisible or obscured by another element | This error is being triggered by the fallback markup for the `<audio>`, `<video>`, etc. elements and should be retained. |

## aXe
| Violations | Reasoning |
| :---- | :-------- |
| `<html>` element must have a lang attribute | This error is generated from the `about:blank` page in the `<iframe>` example. |
| Links must have discernible text | Ensure that styled HTML guarantees this. |
| `<ul>` and `<ol>` must only directly contain `<li>`, `<script>` or `<template>` elements | Nested lists are [valid markup](https://developer.mozilla.org/en-US/docs/Learn/HTML/Introduction_to_HTML/HTML_text_fundamentals#Nesting_lists). |
| `<video>` elements must have an audio description track | This error won't apply when the provided `track` attribute is linked to a valid subtitle file. |

| Review | Reasoning |
| :---- | :-------- |
| Elements must have sufficient color contrast | Ensure that styled HTML guarantees this. |

## WAVE
| Error | Reasoning |
| :---- | :-------- |
| Suspicious link text. Link text contains extraneous text or may not make sense out of context. | This is good advice. I'm going with brevity in the document for the sake of expediency, but don't do this in a production environment. |
| Redundant link. Adjacent links go to the same URL. | Links have been given a null value. This error shouldn't appear when actual link `href` values have been included. |