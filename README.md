# Web Development Tasks

A collection of small HTML and CSS practice exercises focused on layout techniques: CSS Grid, Flexbox and utility-first styling with Tailwind CSS.

## Overview

These are short front-end tasks built to practise turning a design into a page. Each folder is a standalone static page with no build step. They are learning exercises, not finished products: the focus is on layout and styling rather than JavaScript behaviour.

## Projects

| Folder | What it practises |
| --- | --- |
| [`grid_keyboard/`](grid_keyboard) | CSS Grid: a numbered grid and a keyboard-style letter grid built with `grid-template-columns` and items spanning several columns, with a header bar using Font Awesome icons |
| [`Mortgage_calculator/`](Mortgage_calculator) | A two-panel mortgage calculator layout (amount, term, interest rate and mortgage type inputs, plus an empty-results panel) built with Flexbox and Grid; layout only, no calculation logic yet |
| [`Personal_card/`](Personal_card) | A glassmorphism profile card with social link buttons, styled with Tailwind CSS (Play CDN) and a small script that applies the button classes |

`Project Images/` and `website-work.jpg` hold reference screenshots.

## Tech stack

| Area | Technology |
| --- | --- |
| Markup | HTML5 |
| Styling | CSS3 (Grid, Flexbox), Tailwind CSS via CDN |
| Icons | Font Awesome (CDN) |
| Scripting | Vanilla JavaScript (Personal_card only) |

## Running locally

No install is needed. Clone the repository and open any project's `index.html` in a browser:

```bash
git clone https://github.com/sulthanularief148/WebDevelopmentTasks.git
cd WebDevelopmentTasks
```

Or serve the folder with a static server, for example `npx serve .`, and open the project you want. `grid_keyboard` and `Personal_card` load Font Awesome and Tailwind from a CDN, so they need an internet connection.

## Author

Built by Sulthanul Arief — WebFarm Technovate (https://webfarmtech.com) · https://arief.pro
