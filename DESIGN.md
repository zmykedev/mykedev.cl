---
name: "MykeDev"
description: "A blue, typography-led product portfolio for Maikol Zapata"
colors:
  primary: "#0044cc"
  primary-deep: "#003098"
  primary-soft: "#b6c4ff"
  secondary: "#b51d04"
  ink: "#0b1c30"
  muted: "#434654"
  surface: "#f8f9ff"
  white: "#ffffff"
  surface-low: "#eff4ff"
  surface-mid: "#e5eeff"
  outline: "#c4c5d7"
  dark: "#031427"
  dark-mid: "#102034"
  dark-ink: "#eaf1ff"
  dark-muted: "#c4c5d7"
typography:
  display:
    fontFamily: "Baskervville, Georgia, serif"
    fontSize: "clamp(42px, 5.3vw, 68px)"
    fontWeight: 400
    lineHeight: 1.05
    letterSpacing: "-0.035em"
  headline:
    fontFamily: "Baskervville, Georgia, serif"
    fontSize: "clamp(34px, 4vw, 48px)"
    fontWeight: 400
    lineHeight: 1.1
    letterSpacing: "-0.025em"
  title:
    fontFamily: "Bricolage Grotesque, Arial, sans-serif"
    fontSize: "22px"
    fontWeight: 600
    lineHeight: 1.3
  body:
    fontFamily: "Bricolage Grotesque, Arial, sans-serif"
    fontSize: "15px"
    fontWeight: 400
    lineHeight: 1.65
  label:
    fontFamily: "Space Mono, Consolas, monospace"
    fontSize: "10px"
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: "0.035em"
rounded:
  sm: "8px"
spacing:
  gutter: "clamp(18px, 4vw, 48px)"
  section: "clamp(56px, 8vw, 96px)"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.white}"
    rounded: "{rounded.sm}"
    padding: "0 18px"
    height: "48px"
  button-primary-hover:
    backgroundColor: "{colors.primary-deep}"
  button-secondary:
    backgroundColor: "{colors.white}"
    textColor: "{colors.ink}"
    rounded: "{rounded.sm}"
    padding: "0 18px"
    height: "48px"
  button-email:
    backgroundColor: "{colors.white}"
    textColor: "{colors.ink}"
    rounded: "{rounded.sm}"
    padding: "0 18px"
    height: "48px"
  button-outline:
    backgroundColor: "{colors.dark}"
    textColor: "{colors.dark-ink}"
    rounded: "{rounded.sm}"
    padding: "0 18px"
    height: "48px"
  project-row:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    padding: "30px 0"
  project-row-target:
    backgroundColor: "{colors.surface-low}"
    textColor: "{colors.ink}"
    padding: "30px 16px"
---

# Design System: MykeDev

## Overview

**Creative North Star: "The Blue Editorial Register"**

The portfolio pairs a large, literary statement with the practical evidence a hiring team or freelance client needs. Baskervville gives the opening a distinctive voice; compact sans-serif and mono details keep project facts easy to scan. The overall atmosphere is crisp and open rather than ornamental.

Light blue-white surfaces carry most of the page, strong blue marks actions and emphasis, and a restrained red identifies availability. The contact section reverses into a deep navy field. Project entries remain open rows rather than cards, with the authentic MykeDev World image used only beside its own record.

**Key Characteristics:**
- High-contrast blue, pale surfaces, and deep navy contact field
- Expressive serif display paired with practical sans and mono roles
- Open project register separated by thin rules, not card containers
- A clear two-column hero that stacks for mobile

## Colors

The palette gives the blue one clear job, reserves red for a small signal, and uses cool surfaces and navy to carry reading and contact.

### Primary
- **Cobalt Blue**: The main action and emphasis color for the hero link, selected words, project links, and project metadata.
- **Deep Cobalt**: The hover state for the primary action.
- **Pale Cobalt**: Emphasis in the dark contact area and its keyboard focus ring.

### Secondary
- **Signal Red**: Availability and small status labels; it does not replace blue for primary actions.

### Neutral
- **Deep Ink**: Main text on the light surface.
- **Secondary Ink**: Supporting copy, project descriptions, and secondary links.
- **Cool Surface**: Default page ground and header surface.
- **Pure White**: Button and language-control surfaces, plus reverse button text.
- **Low Surface**: Subtle project target state and quiet hover surface.
- **Raised Surface**: The language-control ground and soft image frame.
- **Divider**: Thin rules between sections and project rows.
- **Night Navy**: Contact footer ground.
- **Night Surface**: Secondary hover field in the footer and mobile navigation.
- **Reverse Text**: Main text on the dark footer.
- **Reverse Muted**: Supporting text and footer metadata.

### Named Rules
**The Two-Accent Rule.** Blue owns actions and emphasis; red is reserved for availability and small status labels.

## Typography

**Display Font:** Baskervville (with Georgia and serif fallbacks)

**Body Font:** Bricolage Grotesque (with Arial and sans-serif fallbacks)

**Label/Mono Font:** Space Mono (with Consolas and monospace fallbacks)

**Character:** Baskervville brings a measured editorial voice to the main statement and section headings. Bricolage Grotesque carries descriptions and controls, while Space Mono is limited to short status, project, and footer metadata.

### Hierarchy
- **Display** (400, `clamp(42px, 5.3vw, 68px)`, 1.05): The hero statement; it scales down on narrow screens.
- **Headline** (400, `clamp(34px, 4vw, 48px)`, 1.1): Section and about headings.
- **Title** (600, 22px, 1.3): Project names and compact section labels.
- **Body** (400, 15px, 1.65): Project, stack, and experience copy; line length stays near 62ch.
- **Label** (400, 10–11px, 1.6): Space Mono metadata, dates, and small navigation details.

### Named Rules
**The Serif-to-Sans Rule.** Baskervville carries statements and section headings; descriptions and controls stay in Bricolage Grotesque.

## Layout

The page uses a centered 1120px maximum-width container with fluid side gutters. The hero divides into an eight-to-four column split; project records use a three-to-six-to-three grid for metadata, description, and actions. Stack is a three-column grid and biography/experience is a balanced two-column spread.

Sections use fluid vertical spacing. At 900px the brand role hides and grids tighten; at 760px the hero and project records stack, the desktop navigation hides, and a fixed mobile section bar is available after the hero leaves view. At 420px gutters and controls tighten and the contact heading scales down. The header stays sticky with a thin lower rule.

## Elevation & Depth

The system uses no shadows. Depth comes from the contrast between the light page and dark contact field, the blue action surface, and thin dividers. Image scale is a subtle hover response, not a way to simulate elevation.

### Named Rules
**The Open Register Rule.** Keep projects as full-width editorial rows; do not wrap each entry in a floating card.

## Shapes

Buttons, the language switch, and project image use a restrained 8px corner radius; the mobile navigation keeps that same outer radius and smaller 4px link corners. Dividers are one-pixel rules. Project rows stay open, with no enclosing card border or shadow.

## Components

### Buttons
- **Shape:** Gently rounded corners (8px), 48px minimum height, and 18px horizontal padding.
- **Primary:** Cobalt background with white text; the hover state deepens the blue.
- **Secondary:** White surface with a divider-colored border and ink text.
- **Email:** White contact action on the navy footer.
- **Outline:** Transparent navy-footer action with a muted border and reverse text.
- **Hover / Focus:** Color transitions use 150ms ease-out. Light surfaces use a 3px cobalt focus ring with 4px offset; the dark footer uses pale cobalt.

### Project Rows
- **Structure:** Open 3:6:3 grid for metadata, project description, and actions; stack at 760px.
- **Target State:** A linked project uses a low-blue surface tint with 16px inline padding.
- **Image:** Only MykeDev World carries its authentic local image, cropped to 16:9.

### Navigation
- **Header:** Sticky light surface, 76px minimum height, compact sans-serif links, and a two-state language control.
- **Language Control:** 44px-wide mono options inside an 8px rounded, outlined container; the selected option is navy.
- **Mobile:** Fixed bottom navigation at 760px and below, shown after the hero scrolls away; links are 44px high with a pale-blue keyboard ring.

### Signature
- **Contact Signature:** Inline SVG signature, 220px wide on desktop and 190px on mobile. Paths draw sequentially when the signature enters view; reduced-motion users see it drawn immediately.

## Do's and Don'ts

### Do:
- **Do** use blue for primary actions and emphasis, and red only for status details.
- **Do** keep Baskervville in display roles and Bricolage Grotesque in body and controls.
- **Do** keep project information in open, rule-separated rows.
- **Do** preserve clear keyboard focus on both light and dark surfaces.

### Don't:
- **Don't** turn the project register into repeated cards or add decorative shadows.
- **Don't** add gradients or extra accent colors that compete with the blue and red roles.
- **Don't** use the display serif for dense project descriptions or metadata.
