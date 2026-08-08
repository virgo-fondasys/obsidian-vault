## Purpose

This document evaluates **Tiptap** as a rich-text editor for internal use, with a focus on architecture, extensibility, development effort, and suitability for integration with **Directus (Vue-based)** systems.

The goal is to clarify **what Tiptap provides**, **what it does not**, and the **real engineering cost** behind adopting it.

---

## What Tiptap Is

**Tiptap** is a **headless**, open-source rich-text editor built on top of **ProseMirror**, licensed under **MIT**.

"Headless" means Tiptap provides:

- Editing engine
    
- Document schema
    
- Commands and extension APIs
    

It does **not** provide a mandatory UI.

This is a design choice, not a limitation.

---

## Core Characteristics

### 1. Headless Architecture

- No enforced UI or styling
    
- Full freedom to design custom toolbars, menus, and interactions
    
- UI must be built and wired manually
    

**Implication:**

- Maximum flexibility
    
- Higher development cost compared to opinionated editors
    

---

### 2. Extension System

- Tiptap uses **extensions** (analogous to plugins in Editor.js)
    
- Extensions define:
    
    - Nodes (e.g. paragraphs, tables)
        
    - Marks (e.g. bold, italic)
        
    - Commands and keyboard shortcuts
        

Custom extensions can:

- Modify schema
    
- Add new behaviors
    
- Fully control rendering and interaction
    

**Trade-off:**

- Extremely powerful
    
- Requires understanding ProseMirror + Tiptap APIs
    

---

### 3. Optional UI Layer

Tiptap provides:

- A **Simple Editor** setup
    
- Prebuilt UI components
    

These can accelerate development, but:

- Coverage is incomplete
    
- Some UI components are **paid-only**
    

**Conclusion:** UI support helps, but does not eliminate custom UI work.

---

### 4. Content Interoperability

- Strong copy-paste support from **Google Docs**
    
- Formatting is largely preserved
    

This makes Tiptap suitable for:

- Docs-like editing experiences
    
- Content migration from Google Docs
    

---

### 5. Content Output Formats

Tiptap supports exporting content as:

- **HTML**
    
- **JSON**
    

The JSON format allows:

- Custom rendering pipelines
    
- Framework-specific renderers
    
- Style control independent of editor UI

Example of JSON:
![[Pasted image 20260106160241.png]]

---

## Paid Features (Constraints)

The free core is usable, but some features are locked behind paid plans:

- **DOCX import/export**
    
    - Paid only
        
    - Currently **beta** (not production-safe)
        
- **AI integrations**
    
    - Paid only
        

**Important:**  
If DOCX workflows or AI tooling are hard requirements, free Tiptap alone is insufficient.

---

## Development Realities

### 1. UI Engineering Cost

- All editor UI elements must be implemented manually
    
- Each UI control must be connected to Tiptap commands
    

Pros:

- Clean separation of logic and presentation
    

Cons:

- Significant upfront engineering effort
    
- Higher maintenance burden
    

---

### 2. Framework Constraint: Directus (Vue)

- Tiptap supports component-based UI (React, Vue, etc.)
    
- **Directus uses Vue**, which means:
    
    - Editor UI must be written in Vue
        
    - React examples cannot be reused directly
        

**Impact:**

- Vue knowledge is mandatory
    
- Complex editor components increase implementation time
    

---

### 3. Styling Extensions

- Most extensions provide **functionality only**, not styles
    
- Example: [Table Kit extension](https://tiptap.dev/docs/editor/extensions/nodes/table)
    

When adding extensions:

- Layout, spacing, and visuals must be defined manually
    
- This applies to most extensions unless explicitly stated otherwise
    

---

### 4. Custom Extension Complexity

Creating custom extensions requires:

- Understanding ProseMirror concepts
    
- Familiarity with Tiptap APIs
    

Pros:

- Full control over editor behavior
    
- Ability to build advanced, domain-specific features
    

Cons:

- Steep learning curve
    
- Higher long-term maintenance cost
    

---

## Summary Assessment

Tiptap is **not a plug-and-play editor**.

It is best described as:

- An editor framework, not a finished product
    

**Good fit if:**

- Full customization is required
    
- UI ownership is acceptable
    
- Engineering capacity is available
    

**Poor fit if:**

- Fast setup is required
    
- Rich UI is expected out of the box
    
- DOCX workflows are mandatory without paying
    

---

## Comparison: Tiptap vs Editor.js

|Aspect|Tiptap|Editor.js|
|---|---|---|
|Architecture|Headless, schema-based (ProseMirror)|Block-based, opinionated|
|UI Provided|Optional, partial, some paid|Basic UI included|
|Customization Depth|Very high|Medium|
|Extension / Plugin Model|Extensions (deep schema control)|Plugins (block-level)|
|Styling Responsibility|Fully manual|Mostly manual|
|Output Format|HTML, JSON|JSON|
|Google Docs Copy-Paste|Strong|Limited|
|DOCX Import/Export|Paid, beta|Not supported|
|Learning Curve|Steep|Moderate|
|Best Use Case|Complex, Docs-like editors|Structured content blocks|
|Framework Integration|React / Vue / others|Framework-agnostic|

---

## Final Verdict

- **Choose Tiptap** if you need a highly customizable, document-style editor and are willing to pay the engineering cost.
    
- **Choose Editor.js** if you want faster setup, simpler mental models, and block-based content without deep schema control.
    
Tiptap buys power with complexity. Editor.js buys simplicity with constraints.