# Xumo TV Interest Survey: Custom Checkbox Tiles

A post-signup "Thank you" page for Xumo TV where viewers choose the kinds of content they care about. Each interest is a large, tappable **icon tile**, and choosing one shows an **animated checkmark overlay**. It's built with **HTML, CSS Grid and CSS-only state styling**, and connected to an **Oracle Responsys** form for saving preferences.

**[View the live demo →](https://xumo-web-survey-form.netlify.app)**

![Interest tiles with Movies and Music selected](screenshots/selected-tiles.png)

---

## Overview

After a viewer answers a survey, this page thanks them and asks one more question: *"Want to change your interests?"* Six tiles (**Movies, Sports, Kids, Music, News and Free**) let them pick as many as they like before pressing **Save preferences**. Their choices go back to the marketing platform to personalize future recommendations and emails. A second page, `thankyou_phase2.html`, handles the follow-up step.

## Tech stack

| Layer | Used for |
| --- | --- |
| **HTML5** | `<fieldset>` and `<legend>` grouping, native checkboxes, hidden fields for the marketing platform |
| **CSS3** | CSS Grid layout, custom properties (`--clr-dark` and others), transitions, the `:checked` overlay, a breakpoint at 48rem |
| **Oracle Responsys** | Form handling and the `savePref()` script that posts preferences back to the subscriber's profile |
| **Google Fonts** | Work Sans |

## How it's built

### Big tiles, real checkboxes
Each tile keeps a real `<input type="checkbox">`. Instead of hiding it, the input is made transparent and stretched over the whole tile, so **the entire tile is the tap target** while the browser's native checkbox behavior stays in place:

```css
input[type="checkbox"] {
  opacity: 0;
  position: absolute;
  inset: 0;          /* top, right, bottom, left: 0 */
  z-index: 99;
  cursor: pointer;
}
```

### Selected state with CSS only
The overlay is a sibling of the input, so CSS alone can show it when the box is ticked. No JavaScript is needed for the visual state:

```css
input:checked ~ .interest__overlay { opacity: 1; }
input:not(:checked) + label.img__interest--container { border: 2px solid var(--clr-dark); }
```

The overlay fades in over 0.35s with a branded checkmark, and the tile's border changes to match.

### Layout
- CSS Grid places the icon tiles and keeps the page sections (header, content, footer) in proportion.
- Custom properties hold the brand colors, so the theme can be changed in one place.
- At 48rem and wider, the content is centered at a comfortable reading width with more padding.

### Marketing platform integration
Hidden fields pass campaign and launch IDs and the checkbox list (`MOVIES_CB, SPORTS_CB, …`) to Responsys, so each choice maps to a profile field.

## Accessibility

- The six options are grouped in a `<fieldset>` with a `<legend>` that asks the question
- Native checkboxes keep keyboard and screen reader support
- Each tile pairs its icon with a visible text label

## Project structure

```
xumo-web-survey-evergreen/
├── index.html              # Thank-you page with the interest tiles
├── thankyou_phase2.html    # Follow-up confirmation page
├── style.css               # Grid layout, tile and overlay styles
└── images/                 # Category icons, checkmark, logo, background
```

## Run it locally

Clone the repo and open `index.html` in a browser. Saving preferences needs the live Responsys environment, but the tiles and their selected states work locally.

```bash
git clone https://github.com/BrianJ-27/xumo-web-survey-evergreen.git
```

## What this project shows

- Custom form controls that keep native accessibility
- State styling with CSS sibling selectors instead of JavaScript
- Modern layout with CSS Grid and custom properties
- Connecting a front-end form to an enterprise marketing platform

---

*Xumo names, logos and imagery belong to their owner. This repository is shared as a portfolio sample.*
