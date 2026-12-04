# Evently

A responsive landing page for Evently, a fictional site for discovering local events. Built with semantic HTML and CSS as part of Lexicon's front-end developer program (week 5, HTML/CSS).

> Deadline: December 4, 2026.

**Live site:** https://lo-river.github.io/evently-lexicon/

## Built with

- HTML
- CSS (no libraries or frameworks)

## View the project

Open `index.html` in a browser, or use Live Server in VS Code.

## Responsive design

Mobile first, with two main breakpoints:

- `48rem` (768px): tablet
- `64rem` (1024px): desktop, so laptops get the desktop layout

One extra breakpoint at `25rem` (400px) gives the search form the narrower look from the mobile design, but only when there is room for it. Tested from 300px to 1920px wide.

## Accessibility

- Semantic landmarks (`header`, `nav`, `main`, `footer`) and a logical heading order
- Skip link to the main content
- Hidden text on icon-only buttons and links
- Visible focus styles with `:focus-visible`
- Labels on all form fields
- Decorative hero images use `alt=""`, event images have descriptive alt texts in Swedish
- Tested with WAVE (0 errors, 0 contrast errors), keyboard only and VoiceOver

## Use of AI

I used AI (Claude) for planning, explaining concepts and reviewing my code. Suggested solutions were worked through, adapted and tested by me. The images in `images/` were generated with ChatGPT (OpenAI) for this project.

## License & Attribution

This project is based on an exercise from Lexicon.

**Lexicon's material:** the exercise, starter code (including the SVG icons, the color variables and the visually hidden utility), the design images in `design/` and the assignment text in `ASSIGNMENT.md` belong to Lexicon. They are not covered by my license. See Lexicon's copyright notice in [COPYRIGHT.md](COPYRIGHT.md).

**My own work:** my HTML and CSS implementation of the design is licensed under the MIT License, see [LICENSE](LICENSE).

**Third-party material:**

- Content grid layout pattern: Kevin Powell (source in `css/style.css`)
- `overflow-wrap` rule: Josh Comeau, Custom CSS Reset (source in `css/style.css`)
- Fonts: Inter and Poppins via Google Fonts (SIL Open Font License)
- Images in `images/`: generated with ChatGPT (OpenAI)
