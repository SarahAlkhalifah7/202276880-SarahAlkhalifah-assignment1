# Technical Documentation (Assignment 1)

## Overview
This is a static portfolio website built with:
- HTML for structure
- CSS for styling and responsive layout
- JavaScript for interactive features (theme toggle, greeting, smooth scrolling, form validation)

## Sections
- **Hero**: Intro text, greeting, call-to-action buttons, profile card/image.
- **About**: Short bio + optional cards (skills, hobbies, note).
- **Projects**: 2 project cards with placeholder images, tags, and disabled links.
- **Contact**: Form fields (Name, Email, Message) with client-side validation.

## Responsive Design
- Desktop: multi-column layout using CSS Grid:
  - Hero uses 2 columns
  - About uses 3 columns
  - Projects uses 2 columns
  - Contact uses 2 columns
- Mobile/tablet (<= 900px):
  - Layout becomes single-column
  - Navigation collapses into a toggle menu

## JavaScript Features
1. **Time-based greeting**
   - Uses `Date().getHours()` to display “Good morning/afternoon/evening”.
2. **Theme toggle**
   - Toggles `data-theme` attribute on `<body>`
   - Saves theme preference in `localStorage`
3. **Smooth scrolling**
   - Intercepts internal anchor links and uses `scrollIntoView({ behavior: "smooth" })`
4. **Contact form validation**
   - Checks:
     - Name ≥ 2 chars
     - Valid email format
     - Message ≥ 10 chars
   - Displays inline error messages and success status (no backend submission)

## Accessibility Notes
- Skip link for keyboard users
- Form uses labels + inline error messages
- Nav toggle uses `aria-expanded` and `aria-controls`

## Known Limitations / Future Improvements
- No backend form submission (intended by assignment)
- Replace placeholders with real projects and links
- Add animations or additional sections (skills timeline, certificates)
