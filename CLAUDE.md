# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a presentation repository using Slidev (Markdown-based presentations) for creating weekly progress update slides. The project is organized by date (YYYYMMDD format) with each directory containing a separate Slidev presentation project.

## Architecture

- **Date-based directory structure**: Each presentation is in a separate directory named by date (e.g., `20251001`, `20251009`)
- **Slidev framework**: Each presentation directory is a standalone Slidev project with its own:
  - `slides.md` - Main presentation content in Markdown
  - `package.json` - Project dependencies
  - `public/` - Static assets (images, screenshots)
  - `components/` - Custom Vue components (optional)
  - `pages/` - Additional slide pages (optional)
  - `snippets/` - Code snippets for slides (optional)

- **Configuration files**:
  - `netlify.toml` and `vercel.json` - Deployment configurations
  - `.cursor/rules/general.mdc` - Project-specific development rules
  - `instruction.md` - Thai language instructions for presentation content
  - `GEMINI.md` - Project overview documentation

## Commands

Each presentation directory (e.g., `20251001`) has its own package.json. Navigate to the specific directory first:

```bash
cd 20251001  # or the relevant date directory
```

**Development:**
```bash
bun install        # Install dependencies (use Bun, NOT npm)
bun run dev        # Start dev server (usually at http://localhost:3030)
```

**Build:**
```bash
bun run build      # Build for production (outputs to dist/)
bun run export     # Export slides to PDF or other formats
```

## Development Rules (from .cursor/rules/general.mdc)

1. **Always use Bun** as the package manager, never npm
2. **Visual presentation matters**: When adding elements, adjust display for optimal presentation
3. **Slide length**: If a slide topic is too long for one page, split into multiple slides
4. **Emphasis on correctness and aesthetics**: All slides must be both accurate and visually appealing

## Content Patterns

Presentations typically follow this structure:
- Cover slide with title, date, and gradient background
- Overview section with 4 key topics in grid layout
- Individual sections for each topic with detailed progress updates
- Heavy use of Vue Motion animations (`v-motion`) for smooth transitions
- Gradient color scheme (primarily emerald/green tones)
- Mix of Thai and English content
- Screenshots and diagrams in the `public/` directory

## Styling

- Uses Tailwind CSS utility classes extensively
- Custom gradients via inline styles and Slidev theme config
- Primary font: Prompt (Thai-friendly font)
- Monospace font: Fira Code
- Theme: Slidev default with custom color overrides (primary: #10b981)
- Transitions: fade, slide-up

## Initializing New Presentations

When creating a new presentation (as indicated in `instruction.md`), create a new date directory with the standard Slidev structure matching existing directories.

## Git Commit Guidelines

**IMPORTANT**: When creating commits, follow these strict rules:

1. **Keep commit messages short and professional**
2. **Use conventional commits format**: `type: brief description`
   - Examples: `feat: add login page`, `fix: resolve navbar overflow`, `docs: update README`
3. **NEVER include Claude signature or co-author credits**
   - ❌ No `🤖 Generated with [Claude Code]...`
   - ❌ No `Co-Authored-By: Claude <noreply@anthropic.com>`
4. **Write concise, descriptive messages** that clearly state what changed