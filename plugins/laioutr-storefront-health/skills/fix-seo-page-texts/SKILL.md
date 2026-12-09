---
name: fix-seo-page-texts
description: "How to fix a missing or duplicate Meta Title or a missing Meta Description of a Laioutr storefront's Studio pages: read the pages with `seo_list_page_variants`, match the paths a finding names, and propose one new text per page and language with `seo_set_page_title` or `seo_set_page_description`. Use when fixing an SEO finding of type `seoNoTitle`, `seoDuplicateTitle` or `seoNoDescription`, or when asked to write page titles or meta descriptions in Studio. Triggers: 'fix the meta titles', 'write meta descriptions', 'duplicate titles', 'Meta Title fehlt', 'Meta Description schreiben'."
---

# fix-seo-page-texts — page titles and descriptions in Studio

Fixes the three SEO findings that are texts of a Studio page: `seoNoTitle`, `seoDuplicateTitle` and
`seoNoDescription`. Every other SEO finding (404s, noindex, canonical, hreflang, structured data) is not a page text and
is fixed elsewhere.

## Steps

1. **Read the Studio pages once** with `seo_list_page_variants` (`projectId`, `environmentId` of the task). It answers
   each page variant's id, page type, path (one string, or one per locale), label, and its `title` and `description` per
   locale, with the environment's `locales`.
2. **Match each page the finding names to a page variant by its path.** A market's language prefix may stand before the
   path (`/de/about` is the page `/about`), and a page's path may differ per locale.
3. **A page no Studio page matches cannot be fixed here** — a product or category page the shop serves, or a page with a
   route parameter (`/p/:slug`), whose text is a template for every item. Say so and propose nothing for it.
4. **A variant marked `conditional: true`** is one a condition picks among others of the same path: fix the one without
   a condition unless the finding names the condition.
5. **For each matched page and each locale that lacks the text or shares it**, propose `seo_set_page_title` or
   `seo_set_page_description` with `environmentId`, `pageVariantId`, `locale`, `expected` — the current text exactly as
   `seo_list_page_variants` answered it, `''` when there is none — and `value`, the new text.
6. **Leave a text containing `{{` alone**: it is a template filled from the page's data.

## Writing the text

- In that locale's language, from what the page is: its label, its path and its other texts.
- A **Meta Title** is 30 to 60 characters and names the page and the shop.
- A **Meta Description** is 70 to 160 characters and says what the page offers.
- Duplicate titles become distinct, each naming its own page.
- Never invent a fact, a price, a claim or a promise.

## What happens after

Each proposal waits for a person's confirmation; only then the text is written in Studio, and it goes live with the
environment's next deployment. A proposal is refused, and nothing changes, when the text changed in the meantime
(`seoChangedMeanwhile`), the locale is not one of the environment's (`seoLocaleUnknown`), the page is gone
(`seoPageNotFound`), the page is one per item (`seoDynamicPage`) or a text is a template (`seoTemplate`). On a refusal,
read the pages again before proposing anything else. An applied text can be reverted from the Operations Center.
