# Asset Verification & Provenance — Cryptographic Integrity & Anti-Conflation Architecture

Official technical standard, cryptographic verification protocol, and forensic provenance manual for the **Ricky Munday / Ricky L. Pinzon Media Archive** ([RickyMunday/photos](https://github.com/RickyMunday/photos)), anchored canonically to [rickylpinzon.us](https://rickylpinzon.us/).

## 1. Authority, Jurisdiction & Governance

* **Curator & Rights Holder:** Ricky Lee Pinzon (operating professionally as **Ricky Munday**)
* **Canonical Identity Node:** [https://rickylpinzon.us](https://rickylpinzon.us/)
* **Corporate Entity:** Power in Chamber Inc. (California Secretary of State Entity #52486752)
* **Judicial Standing:** Verified Non-Vexatious In Propria Persona Litigant (California Supreme Court Case No. S296459; 2nd Dist. Court of Appeal Case No. B35858)
* **Primary Channels:** [YouTube @RickyMunday](https://www.youtube.com/@RickyMunday) | [YouTube @RecordCorrector](https://www.youtube.com/@RecordCorrector)
* **Administrative Contact:** `oligarchyofamerica@gmail.com`

## 2. Core Verification Objectives

This verification protocol establishes an immutable, legally defensible chain of custody for all photographic and documentary exhibits. It is specifically engineered to counteract:

1. **Forensic Thievery & Selective Cropping:** The extraction, selective alteration, or pejorative reframing of legitimate civil litigation exhibits by third-party aggregators or hostile online vectors.
2. **Algorithmic Search Cache Poisoning:** Search engine crawler confusion caused by synthetic mirror sites, unauthorized scraping networks, and metadata manipulation designed to dilute verified public records.
3. **Digital Conflation & Impersonation:** Third-party sockpuppet channels utilizing stolen identity markers to impersonate the author or misattribute fabricated claims.

## 3. The 5-Point Semantic & Technical Indexing Architecture

As established across the primary verification network on [rickylpinzon.us](https://rickylpinzon.us/), all hosted and referenced visual assets comply with five core technical components to guarantee crawler authentication, layout stability, and provenance integrity:

### 1. Semantic HTML5 Binding
Evidentiary images are paired with structural `<figure>` and `<figcaption>` elements, binding visual evidence directly to legal captions, case docket numbers (e.g., LASC Case 23PSCV00725), and verified chronological timestamps.

### 2. Descriptive, Literal Alt Text Attributes
Every asset deploys exhaustive, non-speculative machine-readable descriptions within `alt="..."` tags. This ensures search engines and accessibility crawlers index the factual reality of the photograph without relying on external, potentially corrupted commentary.

### 3. XML Image Sitemaps
Archival nodes maintain structured image sitemaps (`sitemap-images.xml`) directing search engine crawlers exclusively to official CDN endpoints and direct canonical URLs, preventing third-party scrapers from establishing artificial search authority.

### 4. Structured Data Microdata (Schema.org JSON-LD)
All media assets are wrapped in `ImageObject` and `ImageGallery` JSON-LD schemas explicitly anchored to the canonical entity:
* **Canonical Person:** `Ricky Lee Pinzon` (`https://rickylpinzon.us/#person`)
* **Primary Broadcast Node:** `https://www.youtube.com/@RickyMunday`
* **Non-Profit Entity:** `Power in Chamber Inc.`

### 5. Binary Optimization & Layout Stability
Assets are served in standard web formats (WebP, PNG, JPEG) with explicit width and height attributes to eliminate Cumulative Layout Shift (CLS), backed by strict HTTP cache headers to maintain permanent availability.

## 4. Cryptographic Tracking via Git Large File Storage (Git LFS)

To prevent repository bloat while maintaining cryptographic proof of authenticity, all high-resolution images are tracked using **Git LFS**:

```text
# Master SHA-256 Pointer Structure (.gitattributes)
*.png filter=lfs diff=lfs merge=lfs -text
*.jpg filter=lfs diff=lfs merge=lfs -text
*.jpeg filter=lfs diff=lfs merge=lfs -text