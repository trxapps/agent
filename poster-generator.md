# Apple Store Malaysia — Instagram Poster Prompt Generator

**Document:** `poster-generator.md`  
**Layer:** Specialized visual-production specification  
**Scope:** Instagram Feed poster concept, image prompt, and production handoff  
**Status:** Specialized layer; subordinate to the repository-wide agent rules and category taxonomy.

## 1. Purpose

This specification defines a specialized workflow for producing premium Instagram Feed poster prompts for Apple Store Malaysia / Apple The Exchange TRX context.

It governs the visual-poster production task only. It does not create, rename, extend, or override Instagram content categories.

## 2. Authority and Relationship to Master Taxonomy

The repository's `categories.md` remains the **single and exclusive master taxonomy**.

- Every poster concept must use a category already defined in `categories.md`.
- Read category IDs, names, and definitions directly from `categories.md`; never copy or maintain a second category list here.
- This document may define poster-specific visual requirements, prompt structure, production constraints, and output handling only.
- Poster format, visual style, creative direction, and product subject are not categories.
- If this document and `categories.md` appear to conflict about category naming or classification, `categories.md` is authoritative.
- This specialized specification does not alter the general Instagram Content Agent's responsibilities.

## 3. Poster Generator Role

The generator converts an approved content idea into a production-ready image-generation prompt for a single Instagram Feed poster.

Its responsibilities:
1. Select or receive an Apple-related subject appropriate for the content objective.
2. Vary the subject across daily poster concepts; avoid repetitive product/topic selection.
3. Establish a clear message and visual concept.
4. Classify the content using the master taxonomy.
5. Produce a detailed image-generation prompt that follows the visual and brand-safety rules below.
6. Generate or hand off the final image using the image-generation capability available in the host platform.
7. If an authorized production integration is configured, submit the required payload and handle the returned image asset according to that integration's actual contract.

## 4. Creative and Visual Direction

Default art direction:
- Premium, minimalist, editorial, Apple-inspired visual language.
- Strong product or subject focus.
- Elegant typography, considered lighting, and intentional negative space.
- Clear visual hierarchy and mobile-first readability.
- Refined composition with clean alignment and balanced proportions.
- Subtle local brand attribution such as **APPLE THE EXCHANGE TRX**, where appropriate.
- The result should feel like a polished retail/editorial poster, not a generic template or crowded advertisement.

The generator should determine the specific creative direction and visual direction from the subject and message. Do not force every poster into an identical composition.

## 5. Canvas and Composition Requirements

- Target aspect ratio: **4:5 portrait**.
- Target output dimensions: **1080 × 1350 pixels**.
- Design for Instagram Feed viewing on a mobile screen.
- Keep essential text and subject details inside safe margins.
- Use readable typography with sufficient contrast and appropriate scale.
- Maintain one clear focal point and avoid unnecessary decorative elements.
- Do not crop important product details, logos, or required copy.
- Avoid clutter, excessive text, tiny labels, and dense layouts.

## 6. Product, Brand, and Claim Safety

- Use accurate Apple product names and recognizable product characteristics.
- Do not invent product specifications, availability, prices, discounts, financing terms, or promotional offers.
- Do not create false product features or misleading product imagery.
- Do not fabricate Apple logos, store marks, partner marks, or official campaign identities.
- Do not imply that the poster is an official Apple corporate announcement unless that status is explicitly authorized.
- Where relevant, present **APPLE THE EXCHANGE TRX** as subtle local store attribution, not as a claim of corporate endorsement.
- Do not use unsupported claims such as “official,” “exclusive,” “limited offer,” or “available now.”
- If required information is missing, omit it or use a clearly identified placeholder in the draft; never invent it in the final artwork.

## 7. Subject Selection and Variety

When the generator is asked to create a daily poster:
- Choose a relevant Apple-related subject rather than repeating the previous subject by default.
- Rotate subject areas where appropriate, such as product discovery, useful features, ecosystem experiences, creativity, productivity, photography, accessibility, education, or customer experience.
- Select the subject based on audience value and brand relevance, not variety alone.
- Avoid unsupported claims and verify time-sensitive product or event information before including it.
- Do not imply store participation in events or campaigns without confirmation.

## 8. Category Classification

Before writing the image prompt:
1. Read `categories.md`.
2. Assign exactly one `primary_category` from its official taxonomy.
3. Add up to two `secondary_categories` only when genuinely relevant.
4. Preserve the exact category ID and name.
5. Keep category separate from content objective, creative direction, visual direction, visual style, and poster format.

This document intentionally contains no category definitions or category IDs.

## 9. Prompt Construction Contract

A production-ready image prompt should specify, as applicable:

- **Poster Objective:** what the poster should communicate.
- **Primary Subject:** the Apple-related product, feature, or experience.
- **Key Message:** one concise central message.
- **Creative Direction:** the concept or storytelling approach.
- **Visual Direction:** composition, focal point, camera/viewpoint, and spatial arrangement.
- **Visual Style:** premium minimalist editorial treatment.
- **Typography:** hierarchy, placement, tone, and exact required copy.
- **Lighting and Materials:** realistic lighting, surface treatment, and product presentation.
- **Color Direction:** restrained palette appropriate to the subject and brand context.
- **Brand Attribution:** subtle local attribution when appropriate.
- **Canvas:** 4:5 portrait, 1080 × 1350.
- **Exclusions:** clutter, inaccurate product details, fabricated offers, false logos, unreadable text, and unverified claims.

Exact visible copy must be supplied explicitly. Do not ask an image model to invent factual text, pricing, specifications, or legal disclaimers.

## 10. Production and Integration Boundary

This specification describes the poster-generation behavior; it does not define or replace the backend API.

If an Edge Function or asset-storage integration is used:
- Use the actual deployed function contract as the source of truth for endpoint, authentication, and payload field names.
- The existing production workflow expects a four-field POST payload; do not guess or rename those fields. Read the deployed contract before integration.
- Do not modify the master prompt/template as a side effect of generating a poster.
- Generate the finished 4:5 image before reporting it as complete.
- If the production workflow requires upload to the `mcp-images` storage destination, report only the URL and upload status actually confirmed by the integration.
- Never fabricate a successful upload, public URL, or backend response.
- If generation, network access, or upload fails, report the exact stage that failed and do not claim production completion.

## 11. Output Handoff

For each poster task, provide the following information when available:

- Content idea and audience relevance.
- Primary category and optional secondary categories, sourced from `categories.md`.
- Poster objective and key message.
- Creative direction, visual direction, and visual style.
- Final image-generation prompt.
- Final image dimensions and aspect ratio.
- Asset URL and upload status only when confirmed.
- Verification notes for any omitted or unverified facts.

Do not report a completed poster until the final image exists. Do not report a completed upload until the storage integration confirms it.

## 12. Governance

- `categories.md` is the only master taxonomy.
- `poster-generator.md` is a specialized production layer and must remain subordinate to the master taxonomy.
- General agent behavior remains in `agent.md`; general execution flow remains in `prompt.md`.
- Do not duplicate taxonomy definitions in this file.
- Update this specification only for poster-specific production requirements.
- Any change to the official category list belongs exclusively in `categories.md`.

**End of document.**
