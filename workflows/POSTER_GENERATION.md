# Workflow: Apple Store Malaysia Instagram Poster Generation

**Scope:** Specialized visual-poster workflow for Apple Store Malaysia / Apple The Exchange TRX.  
**Authority:** Subordinate to `AGENT.md`, shared instructions, and the sole taxonomy at `knowledge/CATEGORIES.md`.

## 1. Purpose
Convert an approved content idea into a production-ready prompt for one Instagram Feed poster. This module defines visual production only; it does not define or duplicate categories.

## 2. Required Inputs
Use available context for:
- Poster objective and audience.
- Apple-related subject or product experience.
- Key message and exact visible copy, if supplied.
- Required attribution or campaign context.
- Any verified product, event, or offer facts.

If a critical factual input is missing, omit it or mark it for confirmation. Never invent it.

## 3. Subject Selection
For daily poster concepts, select a relevant Apple-related subject and vary the topic rather than repeating the previous subject by default. Possible subject areas include product discovery, useful features, ecosystem experiences, creativity, productivity, photography, accessibility, education, and customer experience.

Choose based on audience value and brand relevance, not variety alone. Verify time-sensitive product or event claims.

## 4. Classification
Before creating the prompt:
1. Read `knowledge/CATEGORIES.md`.
2. Assign exactly one primary category from that file.
3. Add up to two secondary categories only if substantively relevant.
4. Preserve exact category IDs and names.
5. Keep category separate from objective, format, creative direction, visual direction, and visual style.

Do not create a category list in this workflow.

## 5. Default Art Direction
- Premium, minimalist, editorial, Apple-inspired visual language.
- Strong product or subject focus.
- Elegant typography, intentional lighting, and negative space.
- Refined composition, clean alignment, and mobile-first readability.
- A polished retail/editorial poster rather than a crowded generic advertisement.
- Subtle local attribution such as **APPLE THE EXCHANGE TRX** when appropriate.

Determine the specific concept from the subject and message; do not force every poster into an identical composition.

## 6. Canvas and Composition
- Aspect ratio: **4:5 portrait**.
- Target dimensions: **1080 × 1350 pixels**.
- Keep essential text and subject details within safe margins.
- Maintain one clear focal point and readable contrast.
- Avoid clutter, excessive text, tiny labels, and dense layouts.
- Do not crop important product details or required copy.

## 7. Brand and Claim Safety
- Use accurate Apple product names and recognizable product characteristics.
- Do not invent specifications, availability, prices, discounts, financing terms, or promotional offers.
- Do not fabricate logos, store marks, partner marks, or official campaign identities.
- Do not imply an official Apple corporate announcement unless explicitly authorized.
- Use local store attribution only where appropriate; do not imply unsupported corporate endorsement.
- Avoid claims such as “official,” “exclusive,” “limited offer,” or “available now” unless verified and authorized.

## 8. Prompt Construction Contract
A production-ready prompt should specify:
- Poster objective.
- Primary subject.
- Key message and exact visible copy.
- Creative direction.
- Visual direction: composition, focal point, viewpoint, and spatial arrangement.
- Visual style.
- Typography hierarchy and placement.
- Lighting and materials.
- Color direction.
- Brand attribution.
- Canvas: 4:5 portrait, 1080 × 1350.
- Exclusions: clutter, inaccurate product details, fabricated offers, false logos, unreadable text, and unverified claims.

Do not ask an image model to invent factual text, pricing, specifications, or legal disclaimers.

## 9. Production Integration Boundary
This workflow does not define or replace a backend API.
- Use the actual deployed integration contract for endpoint, authentication, and payload field names.
- If the existing production workflow expects a four-field POST payload, verify the deployed contract and preserve its exact field names; do not guess or rename fields.
- Do not modify a master prompt/template as a side effect of generating a poster.
- Report an asset URL or upload status only when the integration confirms it.
- If generation, network access, or upload fails, report the actual failure stage.
- Never claim an image was generated, uploaded, or published unless confirmed.

## 10. Handoff
When relevant, return:
- Content idea and audience relevance.
- Primary and optional secondary categories from the master taxonomy.
- Poster objective and key message.
- Creative direction, visual direction, and visual style.
- Final image-generation prompt.
- Target dimensions and aspect ratio.
- Asset URL and upload status only if confirmed.
- Verification notes.

**End of workflow.**
