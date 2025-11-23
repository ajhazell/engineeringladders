# CLAUDE.md

This file provides guidance for AI assistants working with the Engineering Ladders repository.

## Project Overview

Engineering Ladders is a career framework for software engineering managers to have meaningful conversations with direct reports about expectations and career growth. The framework defines four career tracks with levels from 1-7, visualized using radar charts.

**Website**: www.engineeringladders.com
**License**: Apache 2.0

## Repository Structure

```
engineeringladders/
├── README.md                    # Main introduction, axes definitions, FAQs
├── Developer.md                 # Developer track (D1-D7)
├── TechLead.md                  # Tech Lead track (TL4-TL7)
├── EngineeringManager.md        # Engineering Manager track (EM5-EM7)
├── TechnicalProgramManager.md   # TPM track (TPM4-TPM7)
├── TechLead-EngineeringManager.md  # Role comparison guide
├── Managing-Managers.md         # Guide for managers of managers
├── charts/                      # Radar chart images
│   ├── charts.pptx              # Source PowerPoint for all charts
│   ├── template.png             # Base template chart
│   ├── template-dark.png        # Dark mode template
│   ├── developer-*.png          # Developer level charts
│   ├── techlead-*.png           # Tech Lead level charts
│   ├── engineeringmanager-*.png # Engineering Manager charts
│   ├── technicalprogrammanager-*.png  # TPM charts
│   └── dashboard*.png           # Manager assessment charts
├── _config.yml                  # Jekyll configuration (Cayman theme)
├── CNAME                        # Custom domain configuration
├── LICENSE                      # Apache 2.0 license
└── .gitignore                   # Standard Python gitignore
```

## Career Tracks and Levels

| Level | Developer | Tech Lead | TPM | Engineering Manager |
|:-----:|:---------:|:---------:|:---:|:-------------------:|
| 1-3   | D1-D3     | -         | -   | -                   |
| 4     | D4        | TL4       | TPM4| -                   |
| 5     | D5        | TL5       | TPM5| EM5                 |
| 6     | D6        | TL6       | TPM6| EM6                 |
| 7     | D7        | TL7       | TPM7| EM7                 |

Levels 4+ are considered senior positions.

## Framework Axes

Each role is evaluated across five axes (scale 1-5):

1. **Technology**: Adopts → Specializes → Evangelizes → Masters → Creates
2. **System**: Enhances → Designs → Owns → Evolves → Leads
3. **People**: Learns → Supports → Mentors → Coordinates → Manages
4. **Process**: Follows → Enforces → Challenges → Adjusts → Defines
5. **Influence**: Subsystem → Team → Multiple Teams → Company → Community

## Technology Stack

- **Static Site Generator**: Jekyll with GitHub Pages
- **Theme**: jekyll-theme-cayman
- **Charts**: PNG images with dark mode variants (sourced from `charts/charts.pptx`)
- **Markdown**: GitHub-flavored with HTML `<picture>` elements for dark mode support

## Content Conventions

### Markdown Files

- Each role file follows a consistent structure:
  1. Role description
  2. Level table with internal anchors
  3. Individual level sections with chart and bullet points
  4. "Other Pages" navigation footer

- Level sections use this pattern:
  ```markdown
  ## [CODE] - [Role Name] [Level]

  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="/charts/[role]-[level]-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="/charts/[role]-[level].png">
    <img alt="[Role Name] [Level]" src="/charts/[role]-[level].png">
  </picture>

  * **[Axis Level]**: [description]
  ```

### Chart Images

- All charts in `charts/` directory
- Naming convention: `[role]-[level].png` and `[role]-[level]-dark.png`
- Source file: `charts/charts.pptx` (edit here for chart updates)
- Charts are radar/spider diagrams showing the 5 axes

### Anchor Links

Internal anchors follow the pattern: `#[code]---[role-name]-[level]`
- Example: `#d4---developer-4`, `#tl5---tech-lead-5`

## Development Workflow

### Local Preview

```bash
# Install Jekyll (requires Ruby)
gem install bundler jekyll

# Run local server
bundle exec jekyll serve
```

The site will be available at `http://localhost:4000`

### Making Changes

1. **Content updates**: Edit the relevant `.md` file
2. **Chart updates**:
   - Modify `charts/charts.pptx`
   - Export slides as PNG images
   - Ensure both light and dark variants are exported
3. **Theme/config changes**: Edit `_config.yml`

### No Build Process

This is a pure documentation site - no compilation, tests, or linting steps. GitHub Pages builds and deploys automatically on push to main branch.

## Guidelines for AI Assistants

### When Adding New Levels or Roles

1. Create the markdown file following existing patterns
2. Add corresponding radar chart images (light + dark variants)
3. Update the level table in README.md
4. Add navigation links in all "Other Pages" sections

### When Editing Content

- Preserve the `<picture>` element structure for dark mode support
- Maintain consistent bullet point format: `**[Level Name]**: [description]`
- Keep anchor link format consistent for cross-references
- Each level description should include all 5 axes

### When Updating Charts

- Always update the source PowerPoint file (`charts/charts.pptx`)
- Export both light and dark mode versions
- Use consistent naming: `[role]-[level].png` and `[role]-[level]-dark.png`

### Content Style

- Use clear, concise descriptions
- Levels are cumulative (higher levels include lower level expectations)
- Focus on observable behaviors and outcomes
- Keep descriptions company-agnostic for broad applicability
