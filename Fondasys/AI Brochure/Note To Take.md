# Data to Determine:
## Marketing Aspect
### A. Purpose
- Awareness?
- Lead generation?
- Product launch?
- Trade show?
- Distributor pitch?
- Or what ?
### B. Target Audience
- Engineers?
- Procurement?
- End consumers?
- Resellers?
- Company ?
- or what ?
### C. Channel
- Print?
- Instagram?
- LinkedIn?
- Email attachment?
- WhatsApp share?
### D. Brochure Format
- Bi-Fold (Half Fold)?
- Tri-Fold (Letter Fold / C-Fold)?
- Gate Fold?
- Double Gate Fold?
- Roll Fold?
- Accordion Fold?
- French Fold (Cross Fold)?
- Parallel Fold?
- Half + Half Fold?
- Die-Cut / Custom Fold?
- Z Fold?
### E. Headline, Subheadline, CTA, Bullet Rules
- Max words?
- Can it be emotional?
- Can it claim performance?
- Can it include numbers?
- We Need it?
- Format ?
- How many bullets?
- Dot bullet or number?
- Tone? Technical or persuasive?
- and others



## Designer Aspect
### A. Fonts
- Primary font?
- Secondary font?
- Fallback?
### B. Colors
- Primary brand color?
- Secondary?
- Accent?
- Background allowed?
### C. Logo placement
- Always top-left?
- Margin rules?
### D. Spacing
- Minimum padding?
- Safe area for print bleed?
### E. Output Types
### D. Export Types
- PNG OR JPG ? Note: we can't choose the format if we planning to use AI Image generation, AI will generate PNG format.
- CMYK or RGB?
- Max file size?
## Developer Aspect
### A. Data Structure
Example: 
```
{
  "product_name": "",
  "category": "",
  "short_description": "",
  "long_description": "",
  "key_benefits": [],
  "technical_specs": [],
  "certifications": [],
  "use_cases": [],
  "target_market": "",
  "product_images": [],
  "logo": "",
  "brand_guideline_version": ""
}
```
### B. AI Model
- We use AI to read PDF or we make our program using python lib?
- What model we use to generate prompt?
- What AI we use to image generation?
### C. Workflow
- We use n8n ? zapier ? or other?
- Fully use AI to generate brochure?
- We integrate AI with third party APP like figma to make it editable?

# The Actual Blockers for Print-Safe AI Brochures

**Text rendering** is the biggest problem. AI image generators still struggle with accurate, clean text — misspellings, inconsistent kerning, broken characters. For a brochure where every word matters, this is a dealbreaker. You'd have to overlay text separately, which defeats the purpose of a fully AI-generated design.

**Raster vs. vector** is the second issue. Print design relies heavily on vector elements (logos, icons, shapes, text) because they scale infinitely without quality loss. AI image generators only produce raster. Your logo will be a bunch of pixels, not a clean vector. Professional print shops will flag this.

**Color space** is the third. AI models work in RGB. Professional print uses CMYK. The conversion isn't trivial — certain RGB colors (vivid blues, bright greens) simply don't exist in CMYK and will look muddy when printed. No AI image generator outputs in CMYK.

**Bleed and trim marks.** Print-safe files need 3mm bleed areas and crop marks. AI generators have no concept of this.

# The 72 DPI Claim

That's a common misconception. DPI is just metadata — it's about how many pixels map to a physical inch. What actually matters is **pixel dimensions**. A 1024×1024 image at 72 DPI and at 300 DPI is the same image — the only difference is how large it prints. At 300 DPI (print standard), that 1024×1024 image prints at roughly 3.4 × 3.4 inches. So the real issue isn't DPI, it's that most AI generators output relatively low pixel counts for print purposes.

Current max outputs from major models: Midjourney can do up to ~2048×2048, DALL-E 3 does 1024×1792 max, Flux/Ideogram are similar ranges. For a standard A4 brochure at 300 DPI, you'd need roughly 2480 × 3508 pixels. So yes, you're short — but not because of "72 DPI." It's because the pixel dimensions aren't large enough for full-page print.

You _can_ upscale with tools like Topaz Gigapixel or Magnific AI, and you can get reasonable print quality. So resolution alone isn't the true blocker.

# Figma
Figma has api to edit the canvas

# AI
We can try to explore AI to use canvas skill to make PPT or even make a design in canva

# Claude + Canva
When you tell the claude to design in the canva it's actually not the claude do the design but it's the Canva AI do the design, the claude only create a prompt then send it to canva. so that's why when we do it the design result always bad because canva AI can't generate a complex design