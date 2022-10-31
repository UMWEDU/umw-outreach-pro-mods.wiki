For some block types, we may attempt to use [block filters](https://developer.wordpress.org/block-editor/reference-guides/filters/block-filters/#blocks-switchtoblocktype-transformedblock) to add functionality to WordPress’s default blocks before developing new ones from scratch.

In addition to considering whether modifying existing blocks is more or less effort than building the blocks from scratch, we must also consider how much flexibility to allow content editors.

For instance, if we repurpose the default Media & Text block for the Text + Image blocks in the mockup, then editors will be able to add arbitrary blocks to the text area, rather than being constrained to one WYSIWYG text area plus a limited number of buttons. This will give any editor the ability to depart from the designs, limited only by their own senses of taste and restraint. Or perhaps block filters can impose those limitations on a default block, with extra effort required.

Current candidates for this treatment:

*   [Intro Text](https://codeandtheory.atlassian.net/wiki/spaces/M/pages/3410886784/Intro+Text) and [Alert](https://codeandtheory.atlassian.net/wiki/spaces/M/pages/3410296918/Alert) — Add new block styles to the Group block (and perhaps Row as well?). “Intro Text” plus three Alert levels.
    
*   [Text + Image](https://codeandtheory.atlassian.net/wiki/spaces/M/pages/3410853917) — Style the default Media & Text block. Will need to further set default styles for buttons added to the text area (or all buttons in general), and possibly limit what blocks are available for the text area.
    
*   [Video](https://codeandtheory.atlassian.net/wiki/spaces/M/pages/3410952263/Video) — Style the default Video component. This appears to be easier than I would have anticipated and I expect we’ll do this regardless of the choices we make for other components.
    
*   [Accordion](https://codeandtheory.atlassian.net/wiki/spaces/M/pages/3410788447/Accordions) — There’s no default block for this, but there is [a highly-rated plugin](https://wordpress.org/plugins/accordion-blocks/) that may be suitable.
    
*   [CTA Breaker](https://codeandtheory.atlassian.net/wiki/spaces/M/pages/3410264106/CTA+Breaker) — This might be done with (somewhat heavy?) modifications to the Cover block. Uncertain whether it would be less effort than implementing from scratch.
    
*   [Image Gallery](https://codeandtheory.atlassian.net/wiki/spaces/M/pages/3410296979/Image+Gallery) — Investigate modifying default Gallery block.
    

Notable non-candidates:

*   [Hero + Intro](https://codeandtheory.atlassian.net/wiki/spaces/M/pages/3407807220) — The responsive behavior and overlapping rectangles here do not seem to me like good candidates to be built with the flexibility of the stock Cover block.