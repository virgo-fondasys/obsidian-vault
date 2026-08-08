# 1. My Core Need
I want to build an **AI-assisted brochure generation system** for a single company.
Key characteristics:
- Volume: **Low frequency** (1–10 brochures per month).
- Use case: Brochures are created for:
    - Events
    - Product promotions
    - Occasional marketing campaigns
- The system must:
    - Accept a **PDF upload** as input.
    - Automatically extract relevant product/marketing content.
    - Use AI to generate structured brochure copy.
    - Produce a **designer-editable brochure draft**.
    - Ensure final output can be **print-safe**.
- The goal is **not full automation**.
- The goal is to **assist marketing and reduce designer workload**.
This is an internal productivity tool, not a SaaS product (at least initially).
It must be scalable in architecture, but does not need heavy infrastructure due to low volume.
# 2. My Core Problem
The current brochure creation process has inefficiencies:
### A. Time-Consuming Design Process
- Designers start from scratch or near scratch.
- Marketing provides PDFs that are not structured.
- Designer must:
    - Extract content manually.
    - Rewrite technical specs into marketing-friendly copy.
    - Format content into brochure layout.
    - Adjust structure multiple times.
This can take **6–10 hours per brochure**.
### B. Unstructured Inputs
- Marketing uploads raw PDFs.
- Information is messy or inconsistently formatted.
- No enforced schema for product data.
- Designer often asks marketing for missing or unclear details.
Result:
- Rework.
- Back-and-forth communication.
- Delays.
### C. Blank Page & Drafting Bottleneck
The real bottleneck is not pure layout.
It’s:
- Copy generation.
- Content structuring.
- Organizing specs into a clear marketing narrative.
Designer time is being used for tasks that could be partially automated.
### D. Need for Print Safety & Brand Control
- Brochure must remain print-safe.
- Designer must control final layout.
- AI should not randomly change visual structure.
- Brand consistency must be preserved.
So full AI layout generation is risky.
# 3. The Solution That Was Proposed
Instead of building a fully automated brochure generator, the recommended solution is:
> A structured AI content engine + Figma template injection workflow.
## Architecture Overview
### 1. Backend (Content Engine Only)
Responsibilities:
- Accept PDF upload.
- Extract text content.
- Convert raw text into structured JSON.
- Call AI to generate:
    - Headline
    - Subheadline
    - Key selling points
    - Product specifications
    - CTA
- Enforce character limits per section.
- Return structured content to frontend/plugin.

Important:  
The backend does NOT:
- Render layout.
- Generate final PDFs.
- Handle print formatting.
- Replace the designer.
It is purely a **content brain**.
### 2. Figma Templates (Designer-Owned System)
The designer creates:
- 1–3 predefined brochure templates.
- Uses:
    - Auto Layout
    - Strict text styles
    - Defined safe margins
    - Fixed structure
- Named layers for programmatic injection (example):
    - `headline_text`
    - `subheadline_text`
    - `bullet_group`
    - `spec_block`
    - `cta_text`
    - `product_image`
The designer owns:
- Visual hierarchy.
- Spacing.
- Typography.
- Print safety.
AI does not control layout.
### 3. Figma Plugin (Injection Layer)
Workflow:
1. User selects template.
2. Plugin calls backend.
3. Backend returns structured brochure content.
4. Plugin duplicates template.
5. Injects content into named layers.
6. Places product image.
7. Designer reviews and refines.
This creates a high-quality first draft automatically.
# 4. What This System Actually Optimizes
It does NOT eliminate designers.
It eliminates:
- Manual copy drafting.
- Manual spec formatting.
- Starting from a blank canvas.
- Repetitive layout building.
- Rewriting product descriptions.
Estimated time reduction:  
From ~6–10 hours → ~1–3 hours of refinement.
# 5. Why This Architecture Fits My Context
Because:
- Volume is low.
- Single company.
- Internal tool.
- Needs scalability but not enterprise-level complexity.
- Designer must stay in control.
- Print safety is critical.
- Over-engineering would be wasteful.
A fully automated PDF renderer would:
- Increase complexity.
- Increase failure points.
- Reduce design control.
- Be unnecessary at this scale.
# 6. Critical Risks Identified
The biggest risk is not AI quality.
It is input quality.
If:
- Marketing uploads inconsistent PDFs.
- There is no structured product schema.
- Data is incomplete.
Then:
- AI output will be messy.
- Designer will still need heavy cleanup.
- Automation benefit drops.
Therefore:  
Structured input validation is essential.
# 7. What I Want From the Next Discussion
I want help refining or designing:
- Backend API contract?
- AI prompt structure and constraints?
- Data schema for product extraction?
- Figma template naming conventions?
- Overall system flow?
- Scalability strategy?
- Risk mitigation strategy?
The goal is to design a realistic, efficient, scalable internal system that meaningfully reduces brochure production time without replacing designers or over-engineering the solution.
You can now use this as a full-context prompt for deeper technical planning.