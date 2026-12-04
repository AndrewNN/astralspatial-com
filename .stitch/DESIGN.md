---
name: Astral Spatial
colors:
  surface: '#EDEBE6'
  surface-dim: '#E5E2DC'
  surface-bright: '#EDEBE6'
  surface-container-lowest: '#EDEBE6'
  surface-container-low: '#E9E6E0'
  surface-container: '#E5E2DC'
  surface-container-high: '#E4E1DB'
  surface-container-highest: '#E0DCD5'
  on-surface: '#141210'
  on-surface-variant: '#2B2825'
  inverse-surface: '#141210'
  inverse-on-surface: '#EDEBE6'
  outline: '#3A3732'
  outline-variant: '#5E5A53'
  surface-tint: '#141210'
  primary: '#141210'
  on-primary: '#EDEBE6'
  primary-container: '#E5E2DC'
  on-primary-container: '#141210'
  inverse-primary: '#EDEBE6'
  secondary: '#2B2825'
  on-secondary: '#EDEBE6'
  secondary-container: '#E5E2DC'
  on-secondary-container: '#2B2825'
  tertiary: '#5E5A53'
  on-tertiary: '#EDEBE6'
  tertiary-container: '#E4E1DB'
  on-tertiary-container: '#2B2825'
  error: '#8C2F22'
---

# Design System: Astral Spatial

**Project ID:** projects/13112958239085774804

## 1. Visual Theme & Atmosphere

A gallery register rather than an agency site. One light ground, hairline
rules, condensed grotesque in caps carrying structure, and a serif for
anything a person actually reads. Catalogue numbering does the work that
boxes, cards and shadows do elsewhere. Nothing is rounded, nothing is shaded,
nothing has a gradient.

The restraint is the point: this is a spatial audio practice pitched at
curators and public-art commissioners, so the page should read as though it
belongs in that world. Five devices carry the whole system — the hairline, a
frame around the page, a small repeated mark drawn from array geometry, the
one action target a visitor is meant to reach, and a watermark of that mark
at page scale sitting under everything. Two rules govern how they meet type:
**a hairline passes over text and text is never masked**, and **type sits on a
flat palette colour, never on a photograph**.

## 2. Color Palette & Roles

### Primary Foundation
- `#EDEBE6` — the ground. One flat value, not a gradient, not an image.
- `#E5E2DC` — band, for a section that steps away from the ground.
- `#E4E1DB` — watermark, the mark at page scale beneath everything.

### Accent & Interactive
There is no accent colour. Emphasis comes from weight, case and rule, never
from hue. The action target is drawn in the same vocabulary as everything
else, distinguished by a 5px depth offset rather than a fill.

### Typography & Text Hierarchy
- `#141210` — primary, for display type and anything that must lead.
- `#2B2825` — body.
- `#5E5A53` — muted, for metadata and secondary labels.
- `#3A3732` — line, the hairline rule. `#141210` where a rule must assert.

### Functional States
Minimal by design. Focus is a visible ring in the primary colour. There are
no filled success or warning states; this is a register, not an application.

**Contrast, measured and not negotiable:** body on ground 12.3:1, primary on
ground 15.7:1, muted on ground 5.75:1, body on band 11.3:1. The floor is
4.5:1 for body and 3:1 for large display text.

## 3. Typography Rules

### Hierarchy & Weights
Two faces, no third. **Archivo Narrow** — a condensed grotesque — set in caps
for structure: section headings, labels, catalogue numbers, navigation.
**Source Serif 4** for body, biography and anything read at length.

Hierarchy comes from case and tracking before it comes from size. A label is
uppercase and tracked; a heading is uppercase and larger; body is sentence
case and untracked.

### Spacing Principles
A 4px base step, with the section rhythm at 48px and the page margin at 28px,
widening at larger viewports. The frame inset is 12px with a 16px gap. Every
spacing value is a step; a new value is a bug.

## 4. Component Stylings

### Buttons
Not filled. The action target is a label with a 5px depth offset and a
hairline, reading as a printed tab rather than a UI button. Minimum 44px tap
height.

### Cards & Work Records
There are no cards. A work record is a row in a register: a catalogue index
(W/01), a title, a short body, and a meta list of scope and status. Separation
comes from a hairline, never from a border box or a shadow.

### Navigation
A wordmark left, a short link set right, a hairline divider, and the contact
action last. Uppercase, tracked, small.

### Inputs & Forms
Almost none. Contact is a link, not a form. Where an input exists it is
16px on mobile so iOS does not zoom.

### The mark and the watermark
One small piece of array geometry — three axes with arrowheads — repeated as a
section separator and an icon, and never explained. At page scale it becomes
a watermark in outline, below everything, lagging the scroll.

## 5. Layout Principles

### Grid & Structure
A single content column inside a hairline frame that surrounds the page
itself, not just its sections. Catalogue numbering runs down the left.

### Whitespace Strategy
Generous and uneven on purpose: much more space above a section heading than
below it, so the heading belongs to what follows.

### Alignment & Visual Balance
Left-aligned throughout. Centred text appears nowhere.

### Responsive Behaviour & Touch
Margin steps 28 → 32 → 40 → 48px across breakpoints. Tap targets at least
44px. Layered text over imagery is wanted at phone width as well as desktop,
but mouse-tracked parallax is not.

## 6. Design System Notes for Stitch Generation

### Language to Use
Editorial, gallery register, catalogue, hairline, frame, condensed grotesque,
serif body, flat ground. Avoid: card, shadow, gradient, rounded, hero banner,
accent colour, glassmorphism.

### Color References
Use the flat ground `#EDEBE6` for every surface unless a band is wanted, then
`#E5E2DC`. Text is `#141210` or `#2B2825`. There is no brand accent — do not
invent one.

### Component Prompts
Describe a work record as a register row with a catalogue index, not as a
card. Describe the action target as a label with depth, not as a filled
button. Keep rules hairline at 1px.

### Incremental Iteration
Change one device at a time — the rule, the frame, the mark, the action
target or the watermark. The system reads as a whole, so two simultaneous
changes make it impossible to tell which one worked.
