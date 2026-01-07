---
name: proposal-maker
description: "Create professional sales proposals as PPTX files using templates, schemas, and offerings. Use when user invokes /output-docs or asks to create proposals, presentations, sales decks, or pitch decks. Requires document-skills plugin for PPTX manipulation. Subcommands: setup (initialize workspace), create-schema (define slide structure), create-offering (product/service definitions), generate (create PPTX)."
---

# Proposal Maker

Generate professional sales proposals as PowerPoint presentations using templates, schemas, and offerings.

**Required:** Install `document-skills@anthropic-agent-skills` plugin for PPTX manipulation.

## Quick Reference

| Command | Purpose |
|---------|---------|
| `/output-docs setup` | Initialize workspace and configure first template |
| `/output-docs create-schema` | Create a new proposal schema |
| `/output-docs create-offering` | Create a new offering from URL or manually |
| `/output-docs generate` | Generate a proposal PPTX |
| `/output-docs add-asset` | Add visual asset to library |
| `/output-docs list-assets` | Show all registered assets |

## Workspace Structure

All proposal data lives in `{repo-root}/.proposal-maker/`:

```
.proposal-maker/
├── templates/           # PPTX template files
├── schemas/             # Schema definitions (.md)
├── offerings/           # Product/service offerings (.md)
├── assets/              # Visual assets library
│   ├── logos/           # Company & product logos
│   ├── illustrations/   # Custom illustrations
│   ├── icons/           # Icon sets
│   ├── photos/          # Team photos, product images
│   ├── infographics/    # Data visualizations, infographics
│   ├── diagrams/        # Process flows, architecture diagrams
│   └── charts/          # Pre-made chart templates
├── output/              # Generated proposals
├── company-profile.md   # Company info + brand language + asset registry
└── settings.json        # Configuration + image preferences
```

## Workflow Decision Tree

```
User request
    │
    ├─ "setup" or workspace missing → Setup Workflow
    ├─ "create schema" or "new schema" → Schema Creation Workflow
    ├─ "create offering" or "add offering" → Offering Creation Workflow
    └─ "create proposal" or "generate" → Proposal Generation Workflow
```

---

## Setup Workflow

Run when: User invokes `/output-docs setup` OR workspace not initialized.

1. Create `.proposal-maker/` directory structure:
   ```
   mkdir -p .proposal-maker/{templates,schemas,offerings,output}
   mkdir -p .proposal-maker/assets/{logos,illustrations,icons,photos,infographics,diagrams,charts}
   ```

2. Ask user for template PPTX file path using AskUserQuestion

3. Copy template to `templates/` directory

4. Use the pptx skill to analyze the template:
   - Run `inventory.py` to extract text shapes to JSON
   - Review each slide's placeholders and content areas

5. Generate `schemas/master-schema.md`:
   - Assign slide types based on layout analysis
   - Map placeholders to variable names
   - Document main elements per slide

6. Ask user for company profile info in stages:

   **Stage A - Basic Info:**
   - Company name
   - Tagline/value proposition
   - Default contact info
   - Website URL (optional)
   - Default proposal validity period

   **Stage B - Brand Assets:**
   - Ask: "Do you have brand guidelines? (file path / no)"
   - If file provided: Extract colors, fonts, style from guidelines
   - If no: Proceed to manual collection in Stages C-E

   **Stage C - Brand Colors:**
   - Primary color (hex code or description like "deep blue")
   - Secondary color
   - Accent color
   - Background color preference

   **Stage D - Typography:**
   - Heading font (or "use template default")
   - Body font (or "use template default")

   **Stage E - Visual Style:**
   - Describe visual style in 1-2 sentences
   - Image preference: "clean and minimal" / "bold and vibrant" / "professional corporate"

   **Stage F - Tone:**
   - Default tone for all proposals (can be overridden per schema)
   - Example: "Bold, direct, subtle humor, yet professional"

   **Stage G - Visual Assets:**
   - Ask: "Do you have visual assets to add (logos, illustrations, diagrams)?"
   - If yes: Ask for folder path or individual files
   - Copy to `.proposal-maker/assets/` organized by type
   - Register each asset in company-profile.md

7. Create `company-profile.md` with all sections:
   - Basic Information
   - Contact Information
   - Proposal Defaults
   - Brand Identity (Logo, Colors, Typography, Visual Style, Tone)
   - Visual Assets registry
   - Image Preferences (all set to "pending" initially)

8. Create `settings.json` with configuration

**Example interaction:**
```
User: /output-docs setup
Claude: I'll set up your proposal workspace. Please provide the path to your
        PPTX template file.
User: ./templates/my-company-template.pptx
Claude: Analyzing template... Found 12 slides with the following layouts:
        - Slide 1: Title slide (title, subtitle placeholders)
        - Slide 2: Content with image (title, body, picture)
        ...
        What's your company name for the default profile?
User: Acme Corp
Claude: Great! What's your company tagline or value proposition?
User: Transforming businesses through innovation
Claude: Do you have brand guidelines I can extract your colors and fonts from?
        (Provide file path or type 'no')
User: no
Claude: No problem! What's your primary brand color?
        (Hex code like #1E40AF or description like "deep blue")
User: #1E40AF
...
```

See [brand-language.md](references/brand-language.md) for complete brand configuration reference.

---

## Schema Creation Workflow

Run when: User invokes `/output-docs create-schema`

1. List available templates:
   ```
   Available templates:
   1. corporate-template.pptx (default)
   2. modern-template.pptx
   ```

2. Ask user which template to base schema on

3. Show template slide inventory and suggest structure based on content

4. Guide user through slide selection:
   - Which slides to include
   - Order of slides
   - Which slide type each represents

5. Ask for schema metadata:
   - Schema name (hyphen-case, e.g., "enterprise-proposal")
   - Schema tone (e.g., "Bold, direct, subtle humor, yet professional")

6. Define variables:
   - Auto-suggest based on placeholder names
   - Ask user for additional custom variables
   - Include descriptions for complex variables

7. Write schema to `schemas/{name}.md`

See [schema-format.md](references/schema-format.md) for complete format reference.

---

## Offering Creation Workflow

Run when: User invokes `/output-docs create-offering`

### From URL

1. Ask user for public product/service URL

2. Use WebFetch to retrieve page content

3. Extract key information:
   - Product/service name
   - Description
   - Key features (as bullet list)
   - Pricing structure

4. Present extracted data for confirmation:
   ```
   I found:

   Title: Enterprise AI Platform
   Description: A comprehensive AI solution that...
   Features: [list]
   Pricing: [structure]

   Is this accurate? (yes/edit/cancel)
   ```

5. Ask for offering ID (hyphen-case, e.g., "ai-platform-enterprise")

6. Write to `offerings/{id}.md`

### Manual Entry

1. Ask guided questions:
   - Offering name
   - Description (2-3 sentences)
   - Key features (one at a time, "done" to finish)
   - Pricing structure (fixed/tiered/custom)
   - Implementation timeline (optional)

2. Generate offering file and confirm

See [offering-format.md](references/offering-format.md) for complete format reference.

---

## Proposal Generation Workflow

Run when: User invokes `/output-docs generate`

1. **Check workspace initialized**
   - If `.proposal-maker/` missing, run Setup Workflow first

2. **Select schema**
   ```
   Available schemas:
   1. master-schema (default)
   2. enterprise-proposal
   3. quick-quote

   Which schema? (number or name):
   ```

3. **Select template** (if schema doesn't specify default)

4. **Collect variable values**
   - Read schema to identify all `{{variables}}`
   - Ask user for each value using AskUserQuestion
   - Apply company profile defaults where applicable

5. **Select offerings** (optional)
   ```
   Include any offerings?
   1. ai-chatbot-enterprise
   2. support-package-premium
   3. training-program

   Enter numbers (comma-separated) or 'none':
   ```

6. **Review and suggest modifications**
   - Analyze content richness vs. schema structure
   - Suggest adding slides if content is extensive
   - Suggest merging/removing slides if content is sparse
   - Ask user to confirm changes

6.5. **Source and style images** (see [Image Integration Workflow](#image-integration-workflow))
   - Scan schema for slides with image elements
   - For each image slot:
     - Check if asset ID specified → use from `assets/`
     - Check if path specified → use directly
     - Otherwise → determine source method (search/generate)
   - Present image plan to user:
     ```
     Images needed for this proposal:

     Slide 2 (Solution): Illustrative image for "AI automation"
       → Suggestion: Search stock images

     Slide 4 (Process): Timeline diagram
       → Suggestion: Generate with brand colors

     Proceed? (yes / customize / skip)
     ```
   - Execute image sourcing based on user response
   - Apply brand styling per learned preferences
   - Store final image paths for PPTX generation

7. **Generate PPTX using pptx skill workflow:**
   - Use `rearrange.py` to duplicate/reorder template slides per schema
   - Generate replacement text content:
     - Follow schema's tone guidelines
     - Lead with client benefits
     - Use specific numbers and outcomes
     - Keep bullet points to 5-7 words
     - Make titles action-oriented
   - Use `replace.py` to apply content while preserving formatting

8. **Save and confirm**
   - Output: `output/{client}-{schema}-{YYYY-MM-DD}.pptx`
   - Provide full path to generated file

---

## Writing Compelling Copy

When generating proposal content, apply these principles:

**Lead with benefits, not features:**
- Bad: "Our platform uses machine learning"
- Good: "Cut response time by 80% with AI-powered automation"

**Use specific numbers:**
- Bad: "Significant cost reduction"
- Good: "Save $2.3M annually"

**Keep bullets concise:**
- Target 5-7 words per bullet
- Start with action verbs

**Match the schema's tone:**
- Read the `schema_tone` field
- Adapt language to match (formal, conversational, bold, etc.)

**Title structure:**
- Use action-oriented titles: "Transform Your Operations"
- Avoid generic titles: "About Us"

---

## Schemas Are Flexible

Schemas are guidelines, not rigid structures. Based on content and context:

**Add slides when:**
- Content is rich and detailed
- Multiple offerings need dedicated slides
- Client has specific concerns to address

**Merge slides when:**
- Content is sparse
- Topics are closely related
- Presentation needs to be shorter

**Remove slides when:**
- Content doesn't apply to this client
- Topic already covered elsewhere
- Time constraints require brevity

Always ask user to confirm suggested modifications before generating.

---

## Image Integration Workflow

This skill integrates with the `/image` skill (image-studio) for sourcing and styling images during proposal generation.

### When Images Are Needed

Identify slides requiring images based on schema elements:

| Slide Type | Image Need | Suggested Source |
|------------|------------|------------------|
| title | Logo, background | Existing asset or SEARCH |
| topics-right | Illustrative image | SEARCH or GENERATE |
| topics-left | Illustrative image | SEARCH or GENERATE |
| team | Team photos | User-provided or asset |
| case-study | Client logo, results graphic | GENERATE for graphics |
| content (with image) | Contextual image | SEARCH or GENERATE |

### Image Source Decision Tree

```
Slide needs image
    │
    ├─ Asset ID specified in schema (e.g., `asset:hero-automation`)
    │   └─ Use from assets/ directory
    │
    ├─ Image type is logo/headshot
    │   └─ Request from user or use registered asset
    │
    ├─ Illustrative/generic image needed (e.g., "business meeting")
    │   └─ Use /image search
    │       → Present 3-5 results from Pexels/Unsplash/Pixabay
    │       → User selects or searches again
    │
    ├─ Custom diagram/branded graphic needed
    │   └─ Use /image generate with brand context
    │       → Include {{primary_color}}, {{accent_color}} in prompt
    │       → Add style modifiers from company profile
    │       → Present result for approval
    │
    └─ Existing image needs brand styling
        └─ Use /image edit
            → Apply overlay/tint based on preferences
            → Resize/crop as needed
```

### Brand-Aware Image Generation

When generating images, construct prompts using brand profile values:

**Diagram/Process Flow:**
```
Clean minimal [N]-step process flow diagram, [description],
using {{primary_color}} as primary color with {{accent_color}} accents,
white background, professional corporate style, no text labels
```

**Abstract Business Concept:**
```
Abstract [concept] visualization, modern corporate style,
[visual_style_keywords], using {{primary_color}} and {{accent_color}},
professional business presentation graphic
```

### Smart Styling Preferences

The system learns user preferences for image styling per image type:

**First-time interaction (per image type):**
```
Stock image selected for header slide.

Would you like me to apply brand styling?
  1. Apply brand overlay ({{primary_color}} at 20% opacity)
  2. Apply subtle color tint
  3. Use image as-is

Your choice (1-3): _

Should I use this approach for ALL header images? (yes/no): _
```

**Preference storage:**
- If "yes": Store preference in company-profile.md → auto-apply from then on
- If "no": Keep asking each time

**Subsequent uses:**
- If preference exists with auto_style=true → apply automatically
- If preference exists with auto_style=false → ask again
- If no preference → ask first-time question

See [image-integration.md](references/image-integration.md) for complete reference.

---

## Asset Management Workflows

### Add Asset Workflow

Run when: User invokes `/output-docs add-asset`

1. Ask for asset file path(s) or folder path

2. Ask for asset type:
   - logo
   - illustration
   - icon
   - photo
   - infographic
   - diagram
   - chart

3. Ask for asset ID (hyphen-case, e.g., "product-ai-logo")

4. Ask for asset name and use case description

5. Copy file(s) to appropriate subfolder in `.proposal-maker/assets/`:
   ```
   logos/           → logo type
   illustrations/   → illustration type
   icons/           → icon type
   photos/          → photo type
   infographics/    → infographic type
   diagrams/        → diagram type
   charts/          → chart type
   ```

6. Register asset in company-profile.md under Visual Assets section:
   ```markdown
   | asset-id | Asset Name | ./assets/type/filename.png | Use case description |
   ```

7. Confirm: "Asset 'asset-id' registered. Use in schemas as `asset:asset-id`"

**Example interaction:**
```
User: /output-docs add-asset
Claude: What asset would you like to add?
        Provide a file path or folder path:
User: ./my-logos/product-logo.png
Claude: What type of asset is this?
        (logo / illustration / icon / photo / infographic / diagram / chart)
User: logo
Claude: What ID should I use for this asset? (hyphen-case)
User: product-ai
Claude: What's the name and use case for this asset?
User: AI Platform Logo - Used for product slides
Claude: ✓ Asset 'product-ai' registered.
        Location: ./assets/logos/product-logo.png
        Use in schemas as: asset:product-ai
```

### List Assets Workflow

Run when: User invokes `/output-docs list-assets`

1. Read company-profile.md Visual Assets section

2. Display assets grouped by type:
   ```
   Visual Assets Library

   LOGOS (3)
   ├── company-primary    Company Logo (Primary)     ./assets/logos/logo.png
   ├── company-light      Company Logo (Light)       ./assets/logos/logo-light.png
   └── product-ai         AI Platform Logo           ./assets/logos/product-ai.png

   ILLUSTRATIONS (2)
   ├── hero-automation    Automation Hero            ./assets/illustrations/automation.png
   └── process-flow       Process Flow               ./assets/illustrations/process.png

   DIAGRAMS (1)
   └── architecture       Solution Architecture      ./assets/diagrams/architecture.png

   Total: 6 assets
   ```

3. Optionally filter by type: `/output-docs list-assets --type logo`

---

## Resources

### references/

- [schema-format.md](references/schema-format.md) - Complete schema file format documentation
- [offering-format.md](references/offering-format.md) - Complete offering file format documentation
- [slide-types.md](references/slide-types.md) - Supported slide types and their typical elements
- [brand-language.md](references/brand-language.md) - Brand language configuration reference
- [image-integration.md](references/image-integration.md) - Image sourcing and styling reference
