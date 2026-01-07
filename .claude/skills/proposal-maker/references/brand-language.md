# Brand Language Reference

This document defines how brand elements are captured during setup and applied throughout proposal generation.

## Purpose

Brand language ensures consistency across all generated proposals by capturing visual identity, tone, and style preferences in the company profile.

## Company Profile Structure

During setup, the following brand elements are captured in `company-profile.md`:

```markdown
---
company_id: "acme-corp"
last_updated: "2026-01-06"
---

# Company Profile: Acme Corporation

## Basic Information

| Field | Value |
|-------|-------|
| Company Name | Acme Corporation |
| Tagline | "Transforming businesses through innovation" |
| Website | https://acme.com |
| Industry | Technology Services |

## Contact Information

| Role | Name | Email | Phone |
|------|------|-------|-------|
| Primary Contact | Jane Smith | jane@acme.com | (555) 123-4567 |

## Proposal Defaults

| Setting | Value |
|---------|-------|
| Validity Period | 30 days |
| Payment Terms | Net 30 |
| Currency | USD |

## Brand Identity

### Logo
| Variant | Path | Usage |
|---------|------|-------|
| Primary | ./assets/logos/logo-primary.png | Default, light backgrounds |
| Light | ./assets/logos/logo-light.png | Dark backgrounds |
| Icon | ./assets/logos/logo-icon.png | Small spaces, favicons |

### Color Palette
| Role | Name | Hex | RGB | Usage |
|------|------|-----|-----|-------|
| Primary | Deep Blue | #1E40AF | 30, 64, 175 | Headers, primary buttons |
| Secondary | Slate | #475569 | 71, 85, 105 | Body text |
| Accent | Amber | #F59E0B | 245, 158, 11 | CTAs, highlights |
| Background | Off-White | #F8FAFC | 248, 250, 252 | Slide backgrounds |
| Surface | White | #FFFFFF | 255, 255, 255 | Cards, content areas |

### Typography
| Role | Font | Weight | Size Range | Usage |
|------|------|--------|------------|-------|
| Heading | Inter | Bold (700) | 24-48px | Slide titles |
| Subheading | Inter | Semi-bold (600) | 18-24px | Subtitles |
| Body | Inter | Regular (400) | 14-18px | Main content |
| Caption | Inter | Light (300) | 12-14px | Footnotes |

### Visual Style
| Element | Value | Notes |
|---------|-------|-------|
| Border Radius | 8px | Rounded corners |
| Shadow | 0 2px 8px rgba(0,0,0,0.1) | Subtle depth |
| Spacing Unit | 16px | Base grid |
| Image Style | Clean, professional, minimal | Avoid cluttered imagery |
| Icon Style | Outlined, 2px stroke | Line icons preferred |

### Tone & Voice

**Written Tone:** Bold, direct, subtle humor, yet professional

**Voice Characteristics:**
- Lead with client benefits
- Use specific numbers and outcomes
- Keep bullets to 5-7 words
- Make titles action-oriented
- Avoid jargon; be accessible

## Visual Assets

### Product Logos
| Asset ID | Name | Path | Description |
|----------|------|------|-------------|
| product-ai | AI Platform | ./assets/logos/product-ai.png | Main product logo |

### Illustrations
| Asset ID | Name | Path | Use Case |
|----------|------|------|----------|
| hero-automation | Automation Hero | ./assets/illustrations/automation.png | Solution slides |

### Infographics
| Asset ID | Name | Path | Use Case |
|----------|------|------|----------|
| roi-breakdown | ROI Breakdown | ./assets/infographics/roi.png | Value proposition |

### Diagrams
| Asset ID | Name | Path | Use Case |
|----------|------|------|----------|
| architecture | Solution Architecture | ./assets/diagrams/architecture.png | Technical slides |

### Charts
| Asset ID | Name | Path | Use Case |
|----------|------|------|----------|
| growth-template | Growth Chart | ./assets/charts/growth.png | Results slides |

### Icons
| Asset ID | Path | Style |
|----------|------|-------|
| icon-set-1 | ./assets/icons/ | Outlined, brand colors |

### Photos
| Asset ID | Name | Path | Use Case |
|----------|------|------|----------|
| team-photo | Team Photo | ./assets/photos/team.jpg | Team slides |

## Image Preferences

### Learned Styling Preferences
| Image Type | Auto-Style | Style Rules |
|------------|------------|-------------|
| header | pending | (Set on first use) |
| team | pending | (Set on first use) |
| product | pending | (Set on first use) |
| diagram | pending | (Set on first use) |
| infographic | pending | (Set on first use) |
| icon | pending | (Set on first use) |
| background | pending | (Set on first use) |

### Preference History
(Auto-populated as user makes styling choices)
```

## Color Palette Best Practices

### Collecting Colors

Always collect hex codes for precise reproduction:

| What to Ask | Example Response |
|-------------|------------------|
| "Primary brand color?" | "#1E40AF" or "deep blue" |
| "Secondary color?" | "#475569" or "slate gray" |
| "Accent/highlight color?" | "#F59E0B" or "amber" |
| "Background preference?" | "#F8FAFC" or "off-white" |

### Color Descriptions to Hex

If user provides description, convert to hex:

| Description | Suggested Hex |
|-------------|---------------|
| Deep blue | #1E40AF |
| Navy | #1E3A5F |
| Teal | #0D9488 |
| Forest green | #166534 |
| Burgundy | #7F1D1D |
| Purple | #7C3AED |
| Coral | #F97316 |
| Gold/amber | #F59E0B |
| Slate/gray | #475569 |
| Charcoal | #1F2937 |

### RGB Conversion

Store both hex and RGB for flexibility:

```markdown
| Role | Hex | RGB |
|------|-----|-----|
| Primary | #1E40AF | 30, 64, 175 |
```

## Typography Guidelines

### Font Collection

Ask for fonts or offer to use template defaults:

```
What font should be used for headings?
(Font name or "use template default")
```

### Weight Mapping

| Weight Name | Numeric |
|-------------|---------|
| Thin | 100 |
| Light | 300 |
| Regular | 400 |
| Medium | 500 |
| Semi-bold | 600 |
| Bold | 700 |
| Extra-bold | 800 |

### Common Font Pairings

| Heading | Body | Style |
|---------|------|-------|
| Inter | Inter | Modern, clean |
| Montserrat | Open Sans | Professional |
| Playfair Display | Source Sans Pro | Elegant |
| Roboto | Roboto | Google standard |
| Arial | Arial | Universal safe |

## Visual Style Keywords

Convert style descriptions to image generation modifiers:

| Brand Description | Image Prompt Modifiers |
|-------------------|------------------------|
| Clean and minimal | "minimalist, clean lines, ample white space, simple" |
| Bold and vibrant | "high contrast, saturated colors, dynamic, energetic" |
| Professional corporate | "polished, traditional, neutral tones, business" |
| Modern tech | "sleek, futuristic, geometric shapes, digital" |
| Warm and approachable | "soft lighting, warm tones, friendly, inviting" |
| Innovative/startup | "fresh, contemporary, bright, forward-thinking" |
| Luxury/premium | "elegant, sophisticated, refined, high-end" |

## Template Variables

All brand elements become available as template variables:

### Auto-filled Variables

| Variable | Source | Usage |
|----------|--------|-------|
| `{{company_name}}` | company-profile.md | Company name |
| `{{company_tagline}}` | company-profile.md | Tagline/value prop |
| `{{company_contact}}` | company-profile.md | Contact info |
| `{{company_logo}}` | company-profile.md | Primary logo path |
| `{{primary_color}}` | company-profile.md | Primary hex color |
| `{{secondary_color}}` | company-profile.md | Secondary hex color |
| `{{accent_color}}` | company-profile.md | Accent hex color |
| `{{background_color}}` | company-profile.md | Background hex color |
| `{{heading_font}}` | company-profile.md | Heading font name |
| `{{body_font}}` | company-profile.md | Body font name |
| `{{visual_style}}` | company-profile.md | Style description |
| `{{today}}` | System | Current date |

### Asset Variables

Reference assets using the `asset:` prefix:

```yaml
- image: "asset:hero-automation"   # Uses ./assets/illustrations/automation.png
- logo: "asset:product-ai"         # Uses ./assets/logos/product-ai.png
```

## Extracting Brand from Guidelines

If user provides a brand guidelines file (PDF, MD, or image):

### Extraction Process

1. Read/analyze the file
2. Extract and confirm:
   - Logo variants and usage rules
   - Color palette with hex codes
   - Typography specifications
   - Spacing guidelines
   - Visual style descriptions
3. Present extracted info:
   ```
   I found the following brand elements:

   Colors:
   - Primary: #1E40AF (Deep Blue)
   - Secondary: #475569 (Slate)
   - Accent: #F59E0B (Amber)

   Typography:
   - Heading: Inter Bold
   - Body: Inter Regular

   Is this correct? (yes / edit)
   ```
4. Populate company-profile.md with confirmed values

### Common Guidelines Formats

| Format | Extraction Method |
|--------|-------------------|
| PDF | Read and analyze visually |
| Markdown | Parse structured content |
| Image | Analyze visually, extract colors |
| Figma URL | WebFetch to extract specs |

## Tone Presets

When collecting tone, offer these presets or custom:

| Preset | Description | Example Copy |
|--------|-------------|--------------|
| Bold & Direct | Confident, action-oriented | "Cut costs by 40%. Start today." |
| Consultative | Collaborative, partnership-focused | "Together, we'll build a solution..." |
| Technical | Precise, data-driven | "Leveraging ML algorithms for 99.9% accuracy" |
| Formal | Traditional, respectful | "We are pleased to present..." |
| Dynamic | Energetic, startup-style | "Ready to disrupt? Let's move fast." |
| Warm | Friendly, approachable | "We're here to help you succeed." |

## Usage in Image Generation

When generating images, construct prompts using brand profile:

### Color References

```
using {{primary_color}} as primary color with {{accent_color}} accents
```

### Style Integration

```
[visual_style_keywords], professional business presentation graphic
```

### Full Prompt Example

```
Clean minimal 4-step process flow diagram showing customer journey,
using #1E40AF as primary color with #F59E0B accents,
white background, minimalist clean lines professional style, no text
```
