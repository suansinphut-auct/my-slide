# Project: Weekly Update Presentation

This directory contains a presentation created with [Slidev](https://sli.dev/), a Markdown-based presentation tool powered by Vue.js.

## Project Overview

*   **Purpose:** To present a weekly progress report for "Suansinphut".
*   **Content:** The presentation covers security updates, SSO implementation status, progress on a "Helpo" UAT, and infrastructure updates for various "AUCT" projects.
*   **Technology:** Slidev, Vue.js, Markdown.
*   **Deployment:** The project is configured for deployment on Netlify, as specified in `netlify.toml`.

## Key Files

*   `weekly/slides.md`: The main file containing the content of the presentation in Markdown format.
*   `weekly/package.json`: Defines project dependencies and scripts for running and building the presentation.
*   `weekly/public/`: Contains static assets like images used in the slides.
*   `weekly/components/`: Holds custom Vue components.
*   `netlify.toml`: Configuration file for deploying the site to Netlify.

## Building and Running

To work with this presentation:

1.  **Install Dependencies:**
    *   The `README.md` suggests using `pnpm`. Run `pnpm install` in the `weekly` directory.

2.  **Run in Development Mode:**
    *   `pnpm run dev`
    *   This will start a local server, typically at `http://localhost:3030`.

3.  **Build for Production:**
    *   `pnpm run build`
    *   This command generates a static version of the presentation in the `dist` directory, which can be hosted on any static web server or service like Netlify.

4.  **Export:**
    *   `pnpm run export`
    *   This command can be used to export the slides into PDF or other formats.

## Development Conventions

*   All slide content is written in `weekly/slides.md`.
*   Styling is a mix of Slidev's built-in themes (`theme-default`), utility classes, and custom CSS within `<style>` blocks in the Markdown file.
*   Images are referenced from the `public` directory (e.g., `<img src="/github-security.png">`).
