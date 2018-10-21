## [aXe](https://www.deque.com/products/axe/)
| Violations | Reasoning |
| :---- | :-------- |
| autocomplete attribute must be used correctly | This is a bug in aXe. [Autocomplete attributes can be beneficial](http://www.maxability.co.in/2018/10/1-3-5-identify-input-purpose/) for cognitive and motor control concerns. |
| &lt;html&gt; element must have a lang attribute | The blank iframe does not have a `lang` attribute declared on it. Make sure that the iframe source points to a document with a proper `lang` attribute declaration. |
| ARIA role must be appropriate for the element | There is [a bug in VoiceOver](https://bugs.webkit.org/show_bug.cgi?id=146930) that necessitates the otherwise redundant declaration of `role="contentinfo"`. |
| Heading levels should only increase by one | A dialog is separate from the regular document order, and effectively it's own self-contained mini-document. | 
| Elements must have sufficient color contrast | Update any low-contrast default browser styles to use acceptable color contrast ratios. |
| &lt;video&gt; elements must have an audio description track | Ensure that your embedded video contains both captions and an audio transcription. |


## [Tenon](https://tenon.io/)
| Error | Reasoning |
| :---- | :-------- |
| This link uses an invalid hypertext reference. | `#` is being used as a placeholder example for the `href` attribute. |
| This text is preformatted. | This is an example of pre-formatted code. |
| This element has a `role` attribute even though native semantics are available. | This is an example of authoring a button using ARIA. Prefer using the `button` element if at all possible. |


## [WAVE](http://wave.webaim.org/)
| Error | Reasoning |
| :---- | :-------- |
| Suspicious alternative text. Alternative text is likely insufficient or contains extraneous information. | This is good advice. I'm going with brevity in the document for the sake of expediency, but don't do this in a production environment. | 
| Suspicious link text. Link text contains extraneous text or may not make sense out of context. | This is good advice. I'm going with brevity in the document for the sake of expediency, but don't do this in a production environment. |
| Skipped heading level. A heading level is skipped. | A dialog is separate from the regular document order, and effectively it's own self-contained mini-document. | 
| Flash. Flash content is present. | This is to demonstrate an `object` element embed. |
| Plugin. An unidentified plugin is present. | This is to demonstrate an `object` element embed. |
| Underlined text. Underlined text is present. | This is to demonstrate the `u` element. |