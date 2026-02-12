# Figma File Structure and Standards

## Overview

A well-structured Figma file is essential for clarity, collaboration, and implementation readiness. File organization should support engineers, stakeholders, and reviewers in navigating the work efficiently.

The file must be logically structured, consistently named, and clearly segmented by phase and flow.

---

## 1. Cover Page (Required – Dedicated Page)

The Figma file must include a dedicated cover page titled:

00_Cover

This page must exist as its own standalone page and must not contain active design work, user flows, components, or exploratory frames. Its sole purpose is to present high-level project identification and establish a professional entry point to the file.

---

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

---

### Setting the Cover as the File Thumbnail (Required)

The primary cover frame must be set as the file thumbnail.

To set the thumbnail in Figma:

1. Navigate to the 00_Cover page.
2. Select the main cover frame.
3. Right-click the frame.
4. Choose “Set as thumbnail”.

This ensures the correct visual preview appears in:

- Figma file browser
- Shared links
- Version history
- Presentation mode

---

### Cover Design Standards

- Use a single clearly defined frame.
- Ensure text remains legible at small (thumbnail) scale.
- Avoid clutter or excessive decorative elements.
- Do not include links, user flows, wireframes, or system components.
- Maintain visual hierarchy and spacing consistency.

The cover should reflect production-level professionalism and intentional presentation.


This page should act as a high-level orientation layer for new viewers.

---

## 2. Page Naming & Order

Figma Pages must follow a clear system to enforce structure and hierarchy.

**Example structure:**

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

---

#### Notes:

- **Design System placement:** The Design System comes before Research and flows because it provides the foundational components, styles, and tokens that inform wireframes and high-fidelity designs.  
- **Large Design Systems:** If the design system is too large to fit neatly within the main file, it must be split into a separate Figma file named clearly (e.g., `ProjectName_DesignSystem`) with a reference link from the main file.  
- **Archive & Sandbox:** Pages 09_Archive and 10_Sandbox are reserved for deprecated iterations, experiments, or exploratory work and should not contain production-ready designs.  

---

## 3. Section Organization Within Pages

Each page must use clearly labeled sections and frames.

For example, within **06_High-Fidelity Designs**:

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

All frames must follow a consistent naming structure.

Recommended format:

FlowName_Step_State

If multiple device screens are done, these should be in their own sections

Avoid generic names such as:
- "Screen 1"
- "Final Final"
- "New Frame"

Naming must support developer clarity and traceability.

---

## 5. Documentation & Linkingg

The Figma file must contain:

- Embedded links to relevant documentation
- Clear reference to business requirements alignment
- Link to prototype starting points
- Clear prototype entry frames labeled "START"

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

- Clearly labeled flow entry points
- Defined user journeys
- Clean, presentation-ready screens
- No duplicate or detached components

Each flow must be fully connected and navigable.

---

## 8. File Clean-Up Prior to Handoff

Before submission:

- Mark all final and approved designs for "Dev-ready" or create a label that notes "Dev-Ready"
- Remove unused styles
- Remove detached components
- Confirm consistent spacing and alignment
- Move all iterations, brainstorming, etc to archive or sandbox
- Confirm page naming consistency

---

## Expected Outcome

The Figma file should:

- Be immediately understandable to a new viewer
- Reflect professional production standards
- Support engineering handoff
- Demonstrate organizational rigor
- Enable efficient review and grading
