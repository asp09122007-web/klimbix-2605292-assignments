# Personal Profile — Anshul Snehal Palai

A one-page personal profile built using **only HTML and CSS** for Assessment 1 (Web Development).

## Finished Result

![Screenshot of Anshul Snehal Palai's personal profile page](screenshot.png)

## DevTools Box Model Screenshot

> To complete this part of the submission: open `assignment.html` in Chrome or Edge, right-click the **About Me** card (`#about`) or header (`#page-header`), select **Inspect**, open the **Computed** tab to view its **Box Model**, save a screenshot as `devtools-box-model.png` in this folder, and uncomment the line below.

<!-- ![DevTools Box Model Screenshot](devtools-box-model.png) -->

## Features & Requirements Covered

- **Semantic HTML5 layout:** `<header>`, `<nav>`, `<main>`, `<section>` (About, Skills, Contact), and `<footer>`
- **Logical heading hierarchy:** `h1` (page title) → `h2` (section headings) → `h3` (skill card headings)
- **Accessible profile image:** `profile.jpg` inside `<figure>` / `<figcaption>` with descriptive `alt` text
- **Validated contact form:** Proper `<label>` elements, three distinct `<input>` types (`text`, `number`, `email`) plus `<textarea>`, and built-in HTML5 validation (`required`, `minlength`, `maxlength`, `min`, `max`)
- **External stylesheet (`style.css`):**
  - Element selectors (`body`, `h1`, `h2`, `p`, `label`, `input`, `textarea`, etc.)
  - Class selectors (`.card`, `.site-nav`, `.skills-list`, `.profile-frame`, `.btn-primary`, etc.)
  - ID selectors (`#page-header`, `#about`, `#skills`, `#contact`, `#profile-photo`, `#submit-btn`)
  - Explicit box model spacing (`box-sizing: border-box`, `margin`, `border`, and `padding`)
  - Custom colour palette using CSS variables and responsive typography (`Inter` with `Segoe UI` / system fallbacks)
- **Responsive layout:** Adapts smoothly for desktop and mobile screens using media queries

## Files in This Repository

| File | Description |
| --- | --- |
| `assignment.html` | Main semantic HTML5 personal profile page |
| `style.css` | External CSS stylesheet with colour palette, layout, and box model rules |
| `profile.jpg` | Profile photograph displayed in the About Me section |
| `screenshot.png` | Full-page screenshot of the finished rendered page |
| `README.md` | Project overview, screenshot preview, and web reflection |

## Reflection: What Happens Between Typing a URL and Seeing the Page

When you type a URL into a browser and press Enter, the browser first asks a DNS (Domain Name System) server to translate the human-readable domain name into the server's numerical IP address. Next, the browser opens a connection to that server (typically using TCP and, for HTTPS sites, a TLS handshake to encrypt communication) and sends an HTTP request asking for the page. The server receives the request, processes it, and sends back an HTTP response containing a status code and the website's HTML file. As the browser parses the HTML to build the DOM (Document Object Model), it discovers and fetches linked resources such as the external CSS stylesheet and images, building the CSSOM (CSS Object Model) alongside it. Finally, the browser combines the DOM and CSSOM into a render tree, calculates each element's size and position using the box model (layout), and paints the pixels onto your screen.

## How to View Locally

Open `assignment.html` directly in any modern web browser (Chrome, Edge, Firefox, or Safari) while keeping `style.css` and `profile.jpg` in the same folder.
