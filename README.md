# Responsive Layout Practice

**Suggested repository name:** `responsive-layout-practice`

A beginner-friendly project for learning HTML and CSS through two small, responsive webpages: a student data table and a card-based page layout. It focuses on choosing the right HTML structure and making content usable on mobile, tablet, and desktop screens.

## Project objectives

- Practice common HTML table elements with meaningful student data.
- Build a page layout from `div` elements and semantic HTML landmarks.
- Use CSS Grid and Flexbox to arrange content.
- Apply mobile-first responsive design techniques.
- Practice readable typography, color contrast, spacing, and keyboard focus styles.

## Technologies

- HTML5
- CSS3
- Visual Studio Code (or any text editor)
- No JavaScript, packages, or external frameworks are required.

## Folder structure

```text
responsive-layout-practice/
├── README.md
├── table-layout/
│   ├── index.html
│   └── style.css
├── div-layout/
│   ├── index.html
│   └── style.css
└── assets/
    └── images/
```

## The table example

Open `table-layout/index.html` to see student information presented as data. The page uses:

- `<table>` to contain the data.
- `<thead>` and `<tbody>` to separate the column headings from the records.
- `<tr>` for each row.
- `<th>` for headings and `<td>` for values.
- A `<caption>` to describe the table to all readers, including assistive technology users.

Tables are useful when information has a meaningful row-and-column relationship. They should not be used to position a webpage's header, sidebar, or footer. On small screens, the table sits inside a horizontally scrollable container so its columns stay readable instead of being squeezed.

## The div example

Open `div-layout/index.html` to see a responsive page with a header, hero section, cards, and footer. Semantic elements such as `<header>`, `<nav>`, `<main>`, `<section>`, and `<footer>` explain the purpose of each page area. `<div>` elements group and style related content, such as each card.

CSS Grid arranges the cards into columns when there is enough room. Flexbox aligns the logo and navigation links and lets them wrap on smaller screens.

## Table layout and div layout

The table page uses table elements because the student records are genuinely tabular data. The div page uses content sections and card containers because a page layout is not tabular data. In both pages, semantic HTML communicates meaning, while CSS controls presentation and layout.

## Responsive web design

Responsive web design helps a page adapt to different screen sizes and input methods. These examples use:

- The viewport meta tag so mobile browsers use the device's actual width.
- A mobile-first base style, with media queries adding roomier layouts at wider widths.
- Flexible widths, `max-width`, and relative units such as `rem` and `%`.
- `clamp()` for headings that scale smoothly within sensible limits.
- Grid and Flexbox for layouts that can adapt as space changes.
- A scrollable table wrapper for the small-screen data table.

The div layout avoids a fixed page width. The table page intentionally allows horizontal scrolling inside the table area only when its columns cannot comfortably fit.

## CSS concepts used

- Selectors, classes, and CSS custom properties.
- Box model, padding, margins, borders, and `box-sizing`.
- Color, typography, and hover/focus states.
- `display: flex` and `display: grid`.
- `minmax()`, `auto-fit`, `gap`, and flexible sizing.
- Media queries and responsive font sizing with `clamp()`.
- `overflow-x: auto` for the table's narrow-screen wrapper.

## Run the project in VS Code

1. Open the project folder in Visual Studio Code.
2. Open `table-layout/index.html` or `div-layout/index.html`.
3. Use **Open with Live Server** if you have the Live Server extension, or open either HTML file directly in a browser.
4. Resize the browser window or use the browser's responsive/device mode to check mobile, tablet, and desktop widths.

Suggested widths to try: **375px** (mobile), **768px** (tablet), and **1280px** (desktop). Check that text remains readable, links are usable, and the div layout does not introduce unwanted horizontal scrolling.

## Expected learning outcomes

After working through the examples, you should be able to:

- Recognize when to use a data table and when to use normal page sections.
- Explain the roles of the main HTML table elements and semantic page landmarks.
- Create responsive card and navigation layouts with CSS Grid and Flexbox.
- Use media queries and flexible CSS values to support different screen widths.
- Check basic readability, keyboard focus, and small-screen usability.
