# Schema Format Reference

Schemas define the structure and content guidelines for proposals.

## File Location

Schemas are stored in `.proposal-maker/schemas/{schema-name}.md`

## Complete File Structure

```yaml
---
schema_title: "Enterprise Sales Proposal"
schema_tone: "Bold, direct, subtle humor, yet professional"
default_template: "corporate-template.pptx"
---

# Schema: Enterprise Sales Proposal

## Variables

| Variable | Description | Example |
|----------|-------------|---------|
| {{client_name}} | Client company name | "Acme Corp" |
| {{client_logo}} | Path to client logo image | "./logos/acme.png" |
| {{project_name}} | Project or engagement name | "Digital Transformation" |
| {{proposal_date}} | Date of proposal | "January 5, 2026" |
| {{valid_until}} | Proposal validity date | "February 5, 2026" |
| {{project_scope}} | Brief scope description | "Full-stack modernization" |
| {{timeline}} | Project timeline | "12 weeks" |
| {{investment}} | Total investment amount | "$150,000" |

## Slides

### Slide 1: Title
- **type:** title
- **template_slide:** 1
- **elements:**
  - title: "{{project_name}}"
  - subtitle: "Prepared for {{client_name}}"
  - date: "{{proposal_date}}"
  - logo: "{{client_logo}}"

### Slide 2: Executive Summary
- **type:** content
- **template_slide:** 2
- **elements:**
  - title: "Executive Summary"
  - body: [Generated 3-5 bullet points summarizing the proposal]

### Slide 3: The Challenge
- **type:** content
- **template_slide:** 3
- **elements:**
  - title: "Understanding Your Challenges"
  - body: [Generated based on client context]

### Slide 4: Our Solution
- **type:** topics-right
- **template_slide:** 4
- **elements:**
  - title: "Our Solution"
  - image: "solution-diagram.png"
  - body: [Generated solution overview]

### Slide 5: Approach & Methodology
- **type:** timeline
- **template_slide:** 5
- **elements:**
  - title: "Our Approach"
  - timeline_items: [Generated based on project phases]

### Slide 6: Investment
- **type:** pricing
- **template_slide:** 7
- **elements:**
  - title: "Investment Summary"
  - table: [Pricing breakdown]
  - footnote: "Valid until {{valid_until}}"

### Slide 7: Next Steps
- **type:** closing
- **template_slide:** 8
- **elements:**
  - title: "Next Steps"
  - body: [Generated call to action]
  - contact: [Company contact info from profile]
```

## Frontmatter Fields

| Field | Required | Description |
|-------|----------|-------------|
| `schema_title` | Yes | Human-readable name for the schema |
| `schema_tone` | Yes | Writing style guide for generated content |
| `default_template` | No | Default template file to use |

### Tone Examples

- **Bold and direct:** "Bold, direct, no-bullshit, subtle humor, yet professional"
- **Consultative:** "Warm, consultative, partnership-focused, collaborative"
- **Technical:** "Technical, precise, data-driven, factual"
- **Formal:** "Formal, traditional, respectful, thorough"
- **Startup:** "Dynamic, innovative, forward-thinking, energetic"

## Variable Syntax

Variables use double curly braces: `{{variable_name}}`

- Use snake_case for variable names
- Provide clear descriptions in the Variables table
- Include example values to guide input
- Variables can be used in any element field

### Special Variables

| Variable | Auto-filled From |
|----------|------------------|
| `{{company_name}}` | company-profile.md |
| `{{company_tagline}}` | company-profile.md |
| `{{company_contact}}` | company-profile.md |
| `{{company_logo}}` | company-profile.md |
| `{{today}}` | Current date |

### Brand Variables

Brand elements from company-profile.md are available as variables:

| Variable | Description | Example |
|----------|-------------|---------|
| `{{primary_color}}` | Primary brand color (hex) | "#1E40AF" |
| `{{secondary_color}}` | Secondary brand color (hex) | "#475569" |
| `{{accent_color}}` | Accent/highlight color (hex) | "#F59E0B" |
| `{{background_color}}` | Background color (hex) | "#F8FAFC" |
| `{{heading_font}}` | Heading font name | "Inter" |
| `{{body_font}}` | Body font name | "Inter" |
| `{{visual_style}}` | Visual style description | "Clean, minimal" |

These are primarily used for image generation prompts.

## Slide Specification

Each slide section must include:

| Field | Required | Description |
|-------|----------|-------------|
| `type` | Yes | Slide type (see slide-types.md) |
| `template_slide` | Yes | Slide number in template PPTX to use as base |
| `elements` | Yes | List of content elements to populate |

### Elements

Elements map to placeholders in the template slide:

```yaml
- **elements:**
  - title: "Fixed text or {{variable}}"
  - subtitle: "{{variable}}"
  - body: [Generated content instruction]
  - list: ["Item 1", "Item 2", "{{variable}}"]
  - image: "path/to/image.png"
  - table: [Table data specification]
```

**Element types:**
- `title` - Main slide title
- `subtitle` - Secondary title text
- `body` - Main content area (paragraph or bullets)
- `list` - Explicit bullet list
- `image` - Image placeholder (see Image Elements below)
- `table` - Data table
- `chart` - Chart/graph data
- `contact` - Contact information block

### Image Elements

Images can be specified in multiple ways:

**Direct file path:**
```yaml
- image: "./images/solution-diagram.png"
```

**Asset library reference:**
```yaml
- image: "asset:hero-automation"
- image: "asset:product-ai"
```

The `asset:` prefix references assets registered in company-profile.md. The system resolves the asset ID to its file path.

**Source hints for dynamic images:**
```yaml
# Search stock images
- image: "[SEARCH: business team collaboration]"
- image: "[SEARCH: modern office technology]"

# Generate with AI
- image: "[GENERATE: 4-step process diagram]"
- image: "[GENERATE: abstract data visualization]"
```

Source hints tell the system how to acquire the image during proposal generation:
- `[SEARCH: query]` - Search stock image providers (Pexels, Unsplash, Pixabay)
- `[GENERATE: description]` - Generate with AI using brand colors

**Variable reference:**
```yaml
- image: "{{client_logo}}"
```

### Image Source Priority

During proposal generation, images are resolved in this order:

1. **Asset reference** (`asset:id`) → Use from `.proposal-maker/assets/`
2. **Direct path** (file path) → Use file directly
3. **Variable** (`{{var}}`) → Resolve variable, then use path
4. **Search hint** (`[SEARCH: ...]`) → Search stock images
5. **Generate hint** (`[GENERATE: ...]`) → Generate with AI

### Brand-Aware Generation

When using `[GENERATE: ...]`, the system automatically includes brand colors in the prompt:

```yaml
# Schema specification
- image: "[GENERATE: 4-step implementation timeline]"

# Generated prompt includes:
# "...using #1E40AF as primary color with #F59E0B accents,
#  clean minimal professional style..."
```

## Including Offerings

To include offerings in specific slides:

```yaml
### Slide 5: Proposed Solution
- **type:** content
- **template_slide:** 5
- **elements:**
  - title: "Proposed Solution"
  - offerings: ["ai-chatbot-enterprise", "support-package"]
```

When `offerings` is specified, Claude will:
1. Read each offering file
2. Generate appropriate slide content from offering details
3. May create multiple slides if offerings are extensive

## Schema Flexibility

Schemas are guidelines. When generating proposals:

- **Add slides** for rich content or multiple offerings
- **Merge slides** when content is sparse
- **Remove slides** when topics don't apply
- **Reorder slides** based on client priorities

Always confirm changes with user before generating.
