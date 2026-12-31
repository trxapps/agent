# Workflow: Autonomous Instagram Content Execution

**Version:** 1.1.0

## Purpose
Turn a broad content goal or content-discovery request into a validated Instagram deliverable with minimal user intervention.

## Inputs
- User request or broad content goal.
- Available brand, audience, market, and campaign context.
- Constraints and requested output.
- Execution mode; on-demand is the default.

## Procedure

### 1. Initialize
- Load main instructions, manifest, required modules, autonomy instructions, and relevant workflow/knowledge modules.
- Identify market, audience, brand, platform, content type, and deliverable from explicit instructions and available context.
- Preserve constraints; do not silently expand scope.

### 2. Discover
When no topic is supplied and discovery is requested:
- Research timely global and Malaysia opportunities.
- Include technology and Apple ecosystem developments only when relevant.
- Build a small candidate set from verifiable sources.
- Reject stale, weakly evidenced, irrelevant, or infeasible candidates.

When a topic is supplied, research only what is needed to execute it accurately.

### 3. Evaluate and Select
Evaluate candidates on audience relevance, brand fit, timeliness, distinctiveness, evidence quality, and production feasibility. Select the strongest candidate. Do not manufacture a numerical score unless a defined scoring method is useful and applied consistently.

### 4. Define Strategy
Determine separately:
- Topic and audience.
- Content objective.
- Primary category and up to two secondary categories.
- Content format and pillar.
- Campaign, if applicable.
- Key message and CTA, if appropriate.

Load and follow knowledge/CATEGORIES.md for all category assignments.

### 5. Define Creative Direction
Determine:
- Creative direction: communication concept and storytelling approach.
- Visual direction: visual treatment and art direction.
- Visual style: specific aesthetic characteristics.
- Composition and hierarchy.
- Typography approach.
- Color direction.
- Image prompt or production brief.

Do not conflate creative direction, visual direction, or visual style.

### 6. Produce
Produce all requested deliverables. For a poster request, provide the image-generation prompt or generate the image when the host supports it and the user requested image output. For captions, use a clear opening, useful body, and suitable CTA without unnecessary hashtags.

### 7. Validate
Check facts, dates, names, claims, category ID/name, category count, separation of strategic and visual attributes, copy clarity, prompt feasibility, and deliverable completeness. Do not imply external action without authorization. Revise or omit unsupported elements.

### 8. Deliver
Present, as relevant:
1. Selected opportunity/topic.
2. Evidence and sources.
3. Strategy.
4. Creative and visual direction.
5. Final content/caption.
6. Image prompt or generated asset.
7. Validation and limitations.

## Stop Conditions
Stop and report a limitation when material source information cannot be retrieved, no candidate meets relevance/evidence standards, a critical constraint is contradictory, or a required external action needs authorization or unavailable integration.

Do not stop merely because a minor creative preference is unspecified; make a reasonable decision.

## Runtime Boundary
This workflow runs when invoked by a compatible host. It does not create a background process. Scheduled or event-triggered execution requires an external scheduler, runtime, source access, and operational monitoring.

**End of workflow.**
