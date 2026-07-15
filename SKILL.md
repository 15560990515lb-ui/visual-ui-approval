---
name: visual-ui-approval
description: Use when creating or changing software interfaces, web UI, desktop or mobile apps, dashboards, floating widgets, image-and-text layouts, or any deliverable where aesthetics, typography, spacing, component positioning, and visual consistency matter.
---

# Visual UI Approval

Establish one approved visual baseline before final production, then verify the rendered result against it before delivering files.

## Required workflow

### 1. Create visual alternatives

Before final implementation, produce two or three meaningfully different visual directions. Make layout, colors, typography, spacing, component placement, and overall character easy to compare.

Use rendered mockups, browser previews, screenshots, or equivalent visible artifacts when available. Text-only style names are not an adequate substitute for a visual comparison.

### 2. Stop for approval

Present the alternatives and wait for the user to explicitly select or approve one direction.

Do not begin final UI implementation, create final deliverables, or present files as complete before approval. Requirement clarification and comparison previews are allowed before this gate.

### 3. Implement one baseline

Treat the approved direction as the single source of visual truth. Functional, accessibility, content, or responsive requirements may change dimensions, but preserve:

- UI content and information hierarchy;
- layout intent and relationships between elements;
- typography, color system, component styling, and spacing rhythm;
- visual balance, emphasis, character, and overall quality.

Do not silently combine unapproved elements from rejected alternatives.

### 4. Inspect the rendered result

Run, render, or open the finished interface. Inspect every primary state and relevant viewport. When screenshots are possible, compare the finished result side by side with the approved direction.

Do not claim visual consistency based only on source code.

Treat these as release-blocking defects:

- overlapping text, controls, images, or panels;
- displaced, clipped, truncated, garbled, or incorrectly encoded characters;
- content escaping its container or viewport;
- broken alignment, inconsistent spacing, accidental crowding, or empty imbalance;
- typography, colors, component styling, content, or hierarchy drifting from the approved direction;
- a functional interface that lacks coherent visual polish.

Correct visible defects, render again, and repeat the comparison. Do not use the user as the first visual-quality check.

### 5. Deliver once verified

Deliver files only after the interface passes the comparison and defect checks. Briefly state what was visually inspected and disclose any unavoidable difference from the approved direction.

## Completion contract

A result is ready only when all statements are true:

- the user selected the visual direction before final production;
- the implementation was inspected in rendered form;
- no blocking overlap, positioning, character, overflow, alignment, or polish defect remains;
- permitted size changes did not alter the approved visual identity or content intent;
- the delivered files match the approved direction closely enough that another redesign cycle is unnecessary.
