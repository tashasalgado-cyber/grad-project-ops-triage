# Figma File Structure & Standards

**Purpose:**  
This document outlines how all Figma files should be organized, documented, and prepared for handoff at the end of a project.  
It is intended for developers, designers, project managers, and stakeholders, ensuring that every team member can understand, navigate, and use the project files effectively.

**Note:**  
The pages and structure described in this document are common recommendations, but not every project will include all of these pages. File organization should always reflect the project scope and specific deliverables.

---

## Overview

A well-structured Figma file is essential for clarity, collaboration, and implementation readiness. File organization should support engineers, stakeholders, and reviewers in navigating the work efficiently.

The file must be logically structured, consistently named, and clearly segmented by phase and flow.

---

## 1. Cover Page (Required – Dedicated Page)

The Figma file must include a dedicated cover page titled:


This page must exist as its own standalone page and must not contain active design work, user flows, components, or exploratory frames. Its sole purpose is to present high-level project identification and establish a professional entry point to the file.

### Required Cover Page Content

The cover page must include:

- Project name
- Collaborators:
  - Designer(s)
  - Developer(s)
  - Project Manager (if applicable)
  - Client (if applicable)
- Relevant date(s) (project duration or submission date)

Optional:

- A subtle creative visual element
- A brand-aligned background treatment
- Client logo (if applicable and appropriate)

The cover should remain clean, minimal, and professional.

### Setting the Cover as the File Thumbnail (Required)

1. Navigate to the 00_Cover page.  
2. Select the main cover frame.  
3. Right-click the frame.  
4. Choose **Set as thumbnail**.  

This ensures the correct visual preview appears in:

- Figma file browser  
- Shared links  
- Version history  
- Presentation mode  

### Cover Design Standards

- Use a single clearly defined frame.  
- Ensure text remains legible at small (thumbnail) scale.  
- Avoid clutter or excessive decorative elements.  
- Do not include links, user flows, wireframes, or system components.  
- Maintain visual hierarchy and spacing consistency.  

---

## 2. Page Naming & Order

Figma Pages must follow a clear system (numerical or logical) to enforce structure and hierarchy.

### Recommended Page Structure

**Numerical Example:**

- 00_Cover  
- 01_Documentation & Links  
- 02_Design System  
- 03_Research  
- 04_User Flows  
- 05_Information Architecture  
- 06_Wireframes  
- 07_High-Fidelity Designs  
- 08_Prototypes  
- 09_Archive  
- 10_Sandbox  

**Logical Example (Recommended):**

- Cover  
- Documentation & Links  
- Design System  
- Research  
- User Flows  
- Information Architecture  
- Wireframes  
- High-Fidelity Designs  
- Prototypes  
- Archive  
- Sandbox  

#### Notes:

- **Design System placement:** Comes before Research because it provides foundational components, styles, and tokens.  
- **Large Design Systems:** If too large for the main file, split into a separate file (e.g., `ProjectName_DesignSystem`) with a reference link from the main file.  
- **Archive & Sandbox:** Reserved for deprecated iterations, experiments, or exploratory work; should not contain production-ready designs.

---

## 3. Section Organization Within Pages

Each page must use clearly labeled sections and frames.

For example, within **High-Fidelity Designs**:

- Onboarding  
- Registration  
- Core Feature Flow  
- Edge Cases  
- Error States  
- Empty States  

Each section should be:

- Grouped spatially  
- Clearly titled with large, visible headers  
- Organized left-to-right in reading order

---

## 4. Screen Naming Conventions

All frames must follow a consistent naming structure:


**Examples:**

- Onboarding_Welcome_Default  
- Registration_Input_Error  
- Dashboard_EmptyState_Default  
- Profile_Edit_Success  

Avoid generic names such as:

- "Screen 1"  
- "Final Final"  
- "New Frame"  

Naming must support developer clarity and traceability.

---

## 5. Documentation & Linking

The Figma file must contain:

- Embedded links to relevant documentation  
- Clear reference to business requirements alignment  
- Link to prototype starting points  
- Clearly labeled prototype entry frames (e.g., "START")  

All prototype flows must have a clearly defined entry screen.

---

## 6. Archive & Sandbox Management

### Archive
Used for:

- Deprecated flows  
- Earlier iterations  
- Exploratory alternatives  

Archived work must be clearly labeled and separated from active designs.

### Sandbox
Used for:

- Experiments  
- Component testing  
- Layout exploration  

The Sandbox must not contain production-ready work.

---

## 7. Prototype Organization

The Prototypes page must include:

- Best on their own page  
- Clearly labeled flow entry points  
- Defined user journeys  
- Clean, presentation-ready screens  
- No duplicate or detached components  

Each flow must be fully connected and navigable.

---

## 8. Specialized Pages: Design System, Research, User Flows, and Information Architecture

### Design System 

- Components, styles, and tokens must be organized into **sections** (e.g., Buttons, Inputs, Cards, Navigation).  
- Each section should be clearly titled and contain visual examples.  
- Include notes or annotations explaining usage guidelines.  
- If the system is large, split into a separate Figma file, but keep references in the main project file.  

### Research 

- Organize findings, personas, and key insights into sections.  
- Clearly label user quotes, survey results, and test artifacts.  
- Maintain chronological or thematic order for clarity.  

### User Flows 

- Display flows logically (start to finish).  
- Include entry points, decision points, and edge cases.  
- Use clear labels and annotations to explain navigation or interactions.  

### Information Architecture 

- Present sitemaps, hierarchies, and content structures.  
- Clearly differentiate primary vs. secondary navigation and grouping of content.  
- Include notes for developers or stakeholders explaining rationale.

---

## 9. Clean-Up Requirements

Before submission:

- Remove unused styles  
- Remove detached components  
- Confirm consistent spacing and alignment  
- Ensure all components use shared styles  
- Confirm page naming consistency  
- Verify logical ordering

---

## Expected Outcome

The Figma file should:

- Be immediately understandable to a new viewer  
- Reflect professional production standards  
- Support engineering handoff  
- Demonstrate organizational rigor  
- Enable efficient review and grading  

File organization quality is considered part of the final design deliverable.
