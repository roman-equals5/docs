# Mintlify Documentation Project

This is a documentation site built with [Mintlify](https://mintlify.com), a modern documentation platform that uses MDX files with YAML frontmatter.

## Project Structure

```
docs/
├── docs.json              # Main configuration (navigation, theme, settings)
├── index.mdx              # Homepage
├── quickstart.mdx         # Quickstart guide
├── development.mdx        # Local development guide
├── api-reference/         # API documentation
│   ├── introduction.mdx   # API overview
│   ├── openapi.json       # OpenAPI specification
│   └── endpoint/          # Individual endpoint docs
├── essentials/            # Core documentation guides
│   ├── markdown.mdx       # Markdown syntax reference
│   ├── code.mdx           # Code block examples
│   ├── images.mdx         # Image handling
│   ├── settings.mdx       # Configuration reference
│   ├── navigation.mdx     # Navigation setup
│   └── reusable-snippets.mdx
├── ai-tools/              # AI tool configuration guides
│   ├── cursor.mdx
│   ├── claude-code.mdx
│   └── windsurf.mdx
├── snippets/              # Reusable content snippets
├── images/                # Image assets
└── logo/                  # Logo files (light.svg, dark.svg)
```

## Key Configuration

### docs.json

The main configuration file controls:
- **name**: Project name displayed in the header
- **colors**: Theme colors (primary, light, dark)
- **navigation**: Tab structure and page groupings
- **logo**: Light/dark mode logo paths
- **navbar**: Top navigation links
- **footer**: Social media links

### Page Frontmatter

Every MDX page requires YAML frontmatter:

```yaml
---
title: "Page Title"           # Required: displayed as page heading
description: "Brief summary"  # Required: used for SEO and navigation
icon: "icon-name"             # Optional: Font Awesome icon
---
```

## Development Workflow

### Local Preview

```bash
# Install Mintlify CLI
npm i -g mint

# Start local dev server
mint dev

# Custom port
mint dev --port 3333

# Check for broken links
mint broken-links

# Update CLI
npm mint update
```

Prerequisites: Node.js v19 or higher

### Deployment

Changes pushed to the default branch are automatically deployed via the Mintlify GitHub app.

## Writing Content

### MDX Format

Files use MDX (Markdown + JSX components). Standard markdown is supported plus Mintlify components.

### Core Components

**Callouts:**
- `<Note>` - Supplementary information
- `<Tip>` - Best practices and shortcuts
- `<Warning>` - Important cautions
- `<Info>` - Neutral context
- `<Check>` - Success confirmations

**Code:**
- Standard fenced code blocks with language tags
- `<CodeGroup>` - Multiple language examples
- `<RequestExample>` / `<ResponseExample>` - API documentation

**Structure:**
- `<Steps>` / `<Step>` - Sequential procedures
- `<Tabs>` / `<Tab>` - Platform-specific content
- `<Accordion>` / `<AccordionGroup>` - Collapsible sections
- `<Card>` / `<CardGroup>` - Feature highlights

**API Documentation:**
- `<ParamField>` - Parameter documentation
- `<ResponseField>` - Response field documentation
- `<Expandable>` - Nested object properties

**Media:**
- `<Frame>` - Image wrapper with optional captions
- Standard `<img>` tags with alt text

### Writing Standards

- Use second person ("you") for instructions
- Write in active voice, present tense
- Start procedures with prerequisites
- Include expected outcomes for major steps
- Test all code examples before committing
- Add language tags to all code blocks
- Include alt text for all images
- Use relative paths for internal links (e.g., `/quickstart`)

## Git Workflow

- Commit frequently with descriptive messages
- Never use `--no-verify` when committing
- Never skip or disable pre-commit hooks
- Create feature branches for significant changes
- Changes to default branch trigger automatic deployment

## Adding New Pages

1. Create an `.mdx` file in the appropriate directory
2. Add required frontmatter (title, description)
3. Add the page path to `docs.json` navigation
4. Run `mint dev` to preview locally

## API Documentation

API docs can be created two ways:
1. **OpenAPI**: Reference an OpenAPI spec in `docs.json`
2. **MDX components**: Use ParamField/ResponseField components manually

The current setup uses `api-reference/openapi.json` for the Plant Store example API.

## Do Not

- Skip frontmatter on any MDX file
- Use absolute URLs for internal links
- Include untested code examples
- Commit without testing changes locally
- Make assumptions about requirements - ask for clarification

## Useful Commands

```bash
mint dev              # Start local server
mint broken-links     # Check for broken links
mint update           # Update CLI version
```

## Resources

- [Mintlify Documentation](https://mintlify.com/docs)
- [MDX VSCode Extension](https://marketplace.visualstudio.com/items?itemName=unifiedjs.vscode-mdx)
- [Prettier Extension](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)
