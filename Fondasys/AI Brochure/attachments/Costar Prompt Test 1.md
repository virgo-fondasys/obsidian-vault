# COSTAR Prompt — Product Flyer as PPTX
## Cayken Magnetic Core Drill SCY-32HD & SCY-42HD

---

## PROMPT

### ⚠️ CRITICAL OUTPUT INSTRUCTION — READ FIRST

**Generate the PPTX file directly.** Do NOT give me a Python script, code snippet, or programming instructions. I want you to create and output the actual .pptx PowerPoint file that I can download immediately.

- ✅ **DO THIS:** Generate the .pptx file directly and give me a download link
- ❌ **DO NOT DO THIS:** Give me Python code, python-pptx scripts, code blocks, or "here's how to create it programmatically"
- ❌ **DO NOT DO THIS:** Tell me to install python-pptx, pip install, or run any script
- ❌ **DO NOT DO THIS:** Show me code and say "run this to generate the file"

If you are capable of generating a .pptx file directly — do that. Only if you are truly unable to generate a .pptx file directly, then clearly tell me "I cannot generate PPTX files directly" and only then provide a Python script as a last resort. But try to generate the file first before falling back to code.

---

### [C] CONTEXT

I am a sales team member at Great Dynamic Indonesia, an authorized distributor of Cayken industrial drilling machinery. I need a **single-page product flyer** designed as a **PowerPoint (PPTX) file** to promote our Magnetic Core Drill to corporate clients. The flyer will be printed and also shared digitally via email and WhatsApp to procurement managers, engineers, and project managers at construction companies, steel fabrication workshops, and shipbuilding yards in Indonesia and Southeast Asia.

All images in this flyer — including the company logo, product machine images, and barcode — must be **placeholders only**. Use clearly labeled placeholder boxes such as `[ Logo Here ]`, `[ Machine Image Here ]`, `[ Barcode Here ]`, etc. I will replace these placeholders with actual images myself after receiving the PPTX file. Do not insert any real images, stock photos, or AI-generated images. Just placeholder boxes with labels.

The product is the **Cayken Magnetic Core Drill**, available in two models: **SCY-32HD** and **SCY-42HD**. This machine is a portable industrial drilling device with a powerful electromagnetic base that clamps onto steel surfaces (beams, plates, columns, tanks) and drills precise circular holes using annular core cutters. The machine body is orange and black — it has a rectangular magnetic base plate at the bottom, a vertical slide rail column, a large orange motor housing with ventilation lines, a black gearbox below the motor, a drill chuck at the bottom, an orange circular feed handle wheel on the side, and a curved carry handle on top. Approximately 220mm wide × 250mm deep × 300-400mm tall.

---

### [O] OBJECTIVE

**Directly generate and output a downloadable .pptx PowerPoint file** — not code, not a script, not instructions. The file should contain:

- **Output format:** A ready-to-download PowerPoint file (.pptx)
- **Slide size:** A4 Portrait (210mm × 297mm / 7.87in × 11.69in)
- **Slides:** Exactly 1 slide only. Do not create multiple slides.
- **All images are placeholders** — labeled boxes only, no real images
- **Purpose:** One complete flyer layout that contains everything — placeholder boxes for product images and logo, specifications, features, accessories, and contact information — all on this single slide.

The flyer must:
1. Immediately show what the product is (magnetic core drill)
2. Have placeholder boxes for both model machine images
3. Present the full specification comparison between SCY-32HD and SCY-42HD
4. List all key features and included accessories
5. Have placeholder boxes for the Great Dynamic Indonesia logo
6. Include a barcode placeholder box

---

### [W] WIREFRAME — STRUCTURED LAYOUT

Below is the exact layout structure of the flyer. Follow this wireframe precisely when building the PPTX slide. The flyer is A4 Portrait (210mm wide × 297mm tall). Each section flows top to bottom. The percentage next to each section indicates how much vertical space it should occupy.

```
┌──────────────────────────────────────────────────────────┐
│ HEADER (5%)                                              │
│                                                          │
│  ┌────────────────┐                                      │
│  │[ GD Logo Here ]│   "Authorized Cayken Distributor"    │
│  └────────────────┘                                      │
│──────────────── orange accent line ─────────────────────│
│                                                          │
│ TITLE AREA (8%)                                          │
│                                                          │
│            ╔═══════════════════════════╗                  │
│            ║  MAGNETIC CORE DRILL      ║  ← Geist Bold   │
│            ║  Industrial Grade         ║  ← Geist Light  │
│            ║  SCY-32HD & SCY-42HD      ║                  │
│            ║  [ 2 Models Available ]   ║  ← badge        │
│            ╚═══════════════════════════╝                  │
│                                                          │
│ PRODUCT IMAGE AREA (30%)                                 │
│                                                          │
│     ░░░░░ subtle orange glow background ░░░░░            │
│                                                          │
│   ┌─ ─ ─ ─ ─ ─ ─ ─ ┐   ┌─ ─ ─ ─ ─ ─ ─ ─ ┐            │
│   │                  │   │                  │            │
│   │   [ SCY-32HD     │   │   [ SCY-42HD     │            │
│   │    Machine       │   │    Machine       │            │
│   │    Image ]       │   │    Image ]       │            │
│   │                  │   │                  │            │
│   │  ~80mm × 100mm   │   │  ~80mm × 100mm   │            │
│   └─ ─ ─ ─ ─ ─ ─ ─ ┘   └─ ─ ─ ─ ─ ─ ─ ─ ┘            │
│       SCY-32HD                SCY-42HD        ← labels   │
│    Φ35mm|1,550W|12kg     Φ50mm|1,700W|13kg   ← stats    │
│                                                          │
│ SPECIFICATION TABLE (27%)                                │
│                                                          │
│  "TECHNICAL SPECIFICATIONS"              ← section title │
│  ┌───────────────┬───────────┬───────────┐               │
│  │ Parameter     │ SCY-32HD  │ SCY-42HD  │ ← orange hdrs │
│  ├───────────────┼───────────┼───────────┤               │
│  │ Core Drill Dia│ Φ35 mm   │ Φ50 mm    │ ← orange val  │
│  │ Input Power   │ 1,550 W  │ 1,700 W   │ ← orange val  │
│  │ No-Load Speed │ 100-830   │ 100-660   │               │
│  │ Max Magnet    │ 14,800 N │ 15,600 N  │ ← orange val  │
│  │ Cutting Depth │ 30 mm    │ 35 mm     │               │
│  │ Stroke        │ 120 mm   │ 130 mm    │               │
│  │ Voltage       │ 110/220V~│ 110/220V~ │               │
│  │ Frequency     │ 50-60 Hz │ 50-60 Hz  │               │
│  │ Cable Length   │ 2.5 m    │ 2.5 m     │               │
│  │ Net/Gross Wt  │ 12/15 kg │ 13/16 kg  │               │
│  └───────────────┴───────────┴───────────┘               │
│                                                          │
│ FEATURES (13%)                                           │
│                                                          │
│  "FEATURES"                              ← section title │
│  ┌──────────────────────┬──────────────────────┐         │
│  │ ✓ Variable Speed     │ ✓ Torque Control     │         │
│  │ ✓ Soft Start         │ ✓ Built-in Cooling   │         │
│  │ ✓ Overload Protect.  │ ✓ Magnesium Alloy    │         │
│  │ ✓ Inner Lubrication  │ ✓ Carbon Brush Access│         │
│  └──────────────────────┴──────────────────────┘         │
│                                                          │
│ WHAT'S IN THE BOX (7%)                                   │
│                                                          │
│  "WHAT'S IN THE BOX"                    ← section title  │
│  ┌──────────────────────────────────────────────┐        │
│  │ Drill Machine • Handle • Wrench • Allen      │        │
│  │ Wrench • Manual • Coolant Bottle • Safety    │        │
│  │ Chain • Tool Box                              │        │
│  └──────────────────────────────────────────────┘        │
│                                                          │
│ FOOTER (10%)                                             │
│──────────────── orange accent line ─────────────────────│
│                                                          │
│  ┌──────────┐                        ┌─ ─ ─ ─ ─ ─ ┐    │
│  │[ GD Logo │  sales@greatdynamic.com│ [ Barcode   │    │
│  │  Here    ]│  www.greatdynamic.com  │   Here ]    │    │
│  │ (small)  │  +62-XXX-XXXX-XXXX    │ XXXX-XXXX   │    │
│  └──────────┘  Jakarta, Indonesia    │ -XXXX       │    │
│                                       └─ ─ ─ ─ ─ ─ ┘    │
│──────────────── orange accent line ─────────────────────│
└──────────────────────────────────────────────────────────┘
```

### WIREFRAME LEGEND

| Symbol | Meaning |
|---|---|
| `┌───┐` Solid border | Table, section box, or fixed layout element |
| `┌─ ─ ─┐` Dashed border | Image placeholder box (to be replaced with real image) |
| `░░░░░` | Subtle background gradient or glow effect |
| `╔═══╗` Double border | Title/headline emphasis area |
| `──── orange accent line ────` | Thin horizontal orange (#E8601C) divider line |
| `← label` | Annotation explaining what that element is (not part of actual design) |

### WIREFRAME SPACING RULES

- **Total height:** 297mm (A4 Portrait)
- **Margins:** 10mm on left, right, and top. 8mm on bottom.
- **Between sections:** 5-6mm vertical gap
- **Fold/column gaps:** Product images have 10mm horizontal gap between the two placeholder boxes
- **Footer layout:** Logo left, contact info center, barcode right — all vertically centered within the footer area
- **Header layout:** Logo left-aligned, distributor text right of logo or below, both vertically centered within header area

### SECTION HEIGHT ALLOCATION

| Section | % of Page | Approx Height |
|---|---|---|
| Header | 5% | ~15mm |
| Title Area | 8% | ~24mm |
| Product Image Area | 30% | ~89mm |
| Specification Table | 27% | ~80mm |
| Features | 13% | ~39mm |
| What's in the Box | 7% | ~21mm |
| Footer | 10% | ~30mm |
| **Total** | **100%** | **~297mm** |

---

### [S] STYLE

**Visual Style:** Industrial, rugged, professional. Heavy machinery product sheet meets modern corporate design. Not consumer retail, not playful.

**Color Palette:**
- Background: Dark black/charcoal (#0F1318)
- Accent: Bold orange (#E8601C) matching the machine color
- Light orange for subtle highlights: #F47B3B
- Primary text: White (#FFFFFF)
- Secondary text: Muted gray (#8A92A3)
- Dividers/borders: (#2A3040)
- Placeholder boxes: Dark gray (#2A3040) fill with dashed white (#FFFFFF) border and white label text centered inside

**Typography:**
- Primary font: **Geist** — use for all text in the flyer (headlines, body, specifications, labels, everything)
- Fallback font: **Arial** — if Geist is not available or not supported in PowerPoint, use Arial instead as the fallback for all text
- **Headlines and titles:** Geist Bold (fallback: Arial Bold)
- **Body text and specifications:** Geist Regular and Geist Light (fallback: Arial Regular and Arial Light)
- No other fonts allowed. The entire flyer must use only Geist, or Arial as fallback.

**Design Elements:**
- Subtle orange glow or gradient behind product image placeholder areas
- Thin orange accent lines as section dividers (see wireframe)
- Text-based checkmarks (✓) for features
- Clean spacing as defined in wireframe spacing rules
- Dark background throughout
- All placeholder boxes clearly visible with dashed borders and centered label text

---

### [T] TONE

Professional, confident, technical. Direct and factual. No hype words like "amazing" or "incredible." Use words like "precision," "industrial grade," "engineered," "reliable."

---

### [A] AUDIENCE

Procurement managers, project engineers, and operations directors at construction companies, steel fabrication workshops, shipbuilding firms, and infrastructure projects. Technically literate people who read spec sheets daily and compare products before purchasing.

---

### [R] RESPONSE FORMAT & CONTENT

**⚠️ REMINDER: Generate the actual .pptx file directly. Do not output Python code or scripts. Give me a downloadable PowerPoint file.**

The .pptx file must contain exactly 1 slide, sized A4 Portrait (210mm × 297mm / 7.87in × 11.69in).

Follow the wireframe layout in section [W] exactly. Here is the content for each section:

**HEADER AREA:**
- Placeholder box (dashed border): `[ Great Dynamic Indonesia Logo ]` — approximately 50mm × 20mm, left-aligned
- Text (Geist Regular): "Authorized Cayken Distributor" — right of or below the logo placeholder
- Thin horizontal orange (#E8601C) accent line spanning full width below header

**TITLE AREA:**
- Headline (Geist Bold, large, centered): "MAGNETIC CORE DRILL"
- Sub-headline (Geist Light, centered): "Industrial Grade — SCY-32HD & SCY-42HD"
- Badge (Geist Bold, small, centered): "2 Models Available" — styled as a small rounded tag with orange border or orange background

**PRODUCT IMAGE AREA:**
- Background: Subtle orange (#E8601C) radial glow behind the placeholder area
- Left placeholder (dashed border): `[ SCY-32HD Machine Image ]` — approximately 80mm × 100mm
- Right placeholder (dashed border): `[ SCY-42HD Machine Image ]` — approximately 80mm × 100mm
- 10mm horizontal gap between the two placeholders
- Both centered horizontally on the slide
- Below left placeholder — label (Geist Bold): "SCY-32HD"
- Below right placeholder — label (Geist Bold): "SCY-42HD"
- Below each label — quick stats (Geist Regular):
  - SCY-32HD: "Φ35mm | 1,550W | 12kg"
  - SCY-42HD: "Φ50mm | 1,700W | 13kg"

**SPECIFICATION TABLE:**
- Section title (Geist Bold): "TECHNICAL SPECIFICATIONS"
- Comparison table (Geist Regular for values, Geist Light for parameter labels):

| Parameter | SCY-32HD | SCY-42HD |
|---|---|---|
| Core Drill Dia | Φ35 mm | Φ50 mm |
| Input Power | 1,550 W | 1,700 W |
| No-Load Speed | 100–830 rpm | 100–660 rpm |
| Max Magnet Force | 14,800 N | 15,600 N |
| Cutting Depth | 30 mm | 35 mm |
| Stroke | 120 mm | 130 mm |
| Voltage | 110/220V~ | 110/220V~ |
| Frequency | 50-60 Hz | 50-60 Hz |
| Cable Length | 2.5 m | 2.5 m |
| Net/Gross Weight | 12/15 kg | 13/16 kg |

- Model name column headers in orange (#E8601C)
- Key differences (Core Drill Dia, Input Power, Max Magnet Force) values highlighted in orange
- All other values in white
- Parameter labels in muted gray (#8A92A3)
- Thin horizontal dividers (#2A3040) between rows
- Table spans full width within margins

**FEATURES SECTION:**
- Section title (Geist Bold): "FEATURES"
- 2-column grid layout (Geist Regular), 4 items per column:

| Column 1 | Column 2 |
|---|---|
| ✓ Variable Speed Control | ✓ Torque Control |
| ✓ Soft Start | ✓ Built-in Cooling System |
| ✓ Overload Protection | ✓ Magnesium Alloy Frame |
| ✓ Inner Lubrication | ✓ Carbon Brush Access |

- Checkmarks (✓) in orange, feature text in white

**WHAT'S IN THE BOX:**
- Section title (Geist Bold): "WHAT'S IN THE BOX"
- Single flowing line (Geist Regular):
  Drill Machine • Handle • Wrench • Allen Wrench • Manual • Coolant Bottle • Safety Chain • Tool Box
- Bullets (•) in orange, text in white

**FOOTER:**
- Thin horizontal orange accent line spanning full width above footer
- Footer is a 3-column layout:
  - **Left:** Placeholder box (dashed border): `[ Great Dynamic Indonesia Logo ]` — approximately 35mm × 15mm
  - **Center:** Contact info (Geist Regular):
    - sales@greatdynamic.com
    - www.greatdynamic.com
    - +62-XXX-XXXX-XXXX
    - Jakarta, Indonesia
  - **Right:** Placeholder box (dashed border): `[ Barcode ]` — approximately 30mm × 15mm, with "XXXX-XXXX-XXXX" text below
- Thin horizontal orange accent line at the very bottom edge

---

### [E] EXCLUSIONS & CONSTRAINTS

- **No Python scripts, code blocks, or programming instructions** — generate the .pptx file directly
- **No real images** — all images must be placeholder boxes only (logo, machines, barcode)
- No pricing or cost information anywhere
- No fonts other than Geist (primary) or Arial (fallback only if Geist is unavailable)
- No bright or colorful backgrounds — dark theme only
- No consumer-retail elements (starbursts, "BUY NOW", sale badges)
- No stock photos, AI-generated images, or downloaded images
- No multiple slides — exactly 1 slide only
- Output must be a downloadable .pptx file
- Do not deviate from the wireframe layout structure

---

### [V] VERIFICATION CHECKLIST

Before finalizing, verify:

- [ ] Output is a directly downloadable .pptx file — NOT a Python script or code
- [ ] Exactly 1 slide, A4 Portrait (210mm × 297mm)
- [ ] Slide layout matches the wireframe in section [W]
- [ ] Section height allocation matches the percentage table in [W]
- [ ] Font is Geist throughout (or Arial as fallback if Geist unavailable)
- [ ] All images are placeholder boxes with dashed white borders — no real images
- [ ] Placeholder: `[ Great Dynamic Indonesia Logo ]` in header (left-aligned)
- [ ] Placeholder: `[ SCY-32HD Machine Image ]` in product area (left)
- [ ] Placeholder: `[ SCY-42HD Machine Image ]` in product area (right)
- [ ] Placeholder: `[ Great Dynamic Indonesia Logo ]` in footer (smaller, left)
- [ ] Placeholder: `[ Barcode ]` in footer (right) with "XXXX-XXXX-XXXX"
- [ ] All placeholder boxes have dark gray (#2A3040) fill with dashed white border
- [ ] Both models labeled with names and quick stats below images
- [ ] Full specification table with all 10 parameters comparing both models
- [ ] Key spec values (drill dia, power, magnet force) highlighted in orange
- [ ] Features section with all 8 features in 2-column grid
- [ ] "What's in the Box" with all 8 accessories in one line
- [ ] Contact info in footer (email, website, phone, address)
- [ ] Orange accent lines above/below header and footer
- [ ] Dark background (#0F1318) throughout
- [ ] Orange accent color is #E8601C
- [ ] No pricing anywhere
- [ ] No real images anywhere
- [ ] No fonts other than Geist or Arial
- [ ] No Python code or scripts in the response

---

*After receiving the PPTX file, I will manually replace all placeholder boxes with actual images (company logo, product photos, barcode).*
