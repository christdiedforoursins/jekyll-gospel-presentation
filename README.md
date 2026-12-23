# The Gospel

## Project Overview

This is a simple, single-page website designed to share a clear and concise explanation of the Gospel message. It's built to be fast, responsive, and easy to navigate on any device. The content is written in Markdown for simple, text-based editing.

## Features

- **Responsive Design:** The layout adapts to any screen size, from wide desktops down to small phones.
- **Sticky Header & Navigation:** The site title (with a basic cross logo) and section links stay visible while reading; the section you are currently reading is highlighted in the nav, and the nav keeps all its links on a single row on small screens (the "The " prefixes are dropped on narrow phones to make room).
- **Smooth Scrolling:** Links within the navigation scroll smoothly to their corresponding sections on the page.
- **Scripture Pull Quotes:** Every verse is set apart in a serif quote block with its reference set in small caps, so it is easy to find and read.
- **FAQ Cards:** Common questions are presented as simple, readable cards.
- **Clear & Simple Content:** The message is structured with headings and short sections in an easy-to-read format.

## Technology Stack

- **HTML5:** Provides the core structure and layout of the website.
- **CSS3:** Handles all styling, including responsive design, typography and accessibility details.
- **Markdown:** Used for writing and organizing the main content in a simple, readable format.
- **SVG:** The minimalist three-crosses-on-a-hill logo (`assets/img/logo.svg`) is plain vector markup, also used as the favicon; the header (nav) logo is a basic cross (`assets/img/cross.svg`).
- **Jekyll:** Static site generator used to build the page (`_config.yaml`, layouts and includes).

## File Structure

- `_config.yaml`: Global site configuration (title, description, author, contact email).
- `index.md`: The main page content written in Markdown.
- `_includes/`: Reusable HTML components.
  - `footer.html`: The site footer, contact link and the "back to top" button.
  - `youtube_embed.html`: Responsive 16:9 YouTube embed.
- `_layouts/`: Defines the basic page structure.
  - `default.html`: The page shell — document head, header with logo and navigation, and the content area.
- `assets/`: Static assets.
  - `css/style.css`: The main stylesheet (design tokens live in the `:root` block at the top).
  - `img/logo.svg`: The three-crosses-on-a-hill logo (used by the hero and the favicon).
  - `img/cross.svg`: A basic cross used for the header (nav) logo.

## How to Edit

1.  **Change Content:** Edit `index.md` to modify the text, add new sections, or update existing ones. Use Markdown syntax for formatting.
2.  **Adjust Styling:** To change colors, fonts, spacing or layout, edit `assets/css/style.css`. Most colors are defined once in the `:root` variables block at the top of the file.
3.  **Swap the Logo:** Replace `assets/img/logo.svg` with another 64 × 64 (`viewBox="0 0 64 64"`) vector image; it is referenced by the hero and the favicon. The header (nav) logo uses `assets/img/cross.svg`, a basic cross.
4.  **Update Navigation:** To add or remove links from the menu, edit the `<nav class="site-nav">` block in `_layouts/default.html`.

This project is open for anyone to use and adapt for sharing the Gospel message.
