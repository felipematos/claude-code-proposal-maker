# Image Integration Reference

This document details how to source and style images during proposal generation using the `/image` skill (image-studio).

## Overview

The proposal-maker integrates with image-studio to:
- **Search** stock images for illustrative/generic visuals
- **Generate** custom images for specific needs (diagrams, branded graphics)
- **Edit** images to apply brand styling (overlays, tints, cropping)

## When to Source Images

### Slide Types Requiring Images

| Slide Type | Typical Image Needs | Preferred Source |
|------------|---------------------|------------------|
| title | Company logo, background | Asset library, SEARCH |
| topics-right | Illustrative visual (left side) | SEARCH, GENERATE |
| topics-left | Illustrative visual (right side) | SEARCH, GENERATE |
| team | Team member photos | Asset library, user-provided |
| case-study | Client logo, results graphic | GENERATE for graphics |
| testimonial | Client logo, headshot | User-provided |
| content (with image) | Contextual illustration | SEARCH, GENERATE |
| section-header | Background image | SEARCH with brand filter |
| comparison | Icons or small visuals | GENERATE, asset library |

### Image Element Types in Schemas

```yaml
# Direct path reference
- image: "./images/solution.png"

# Asset library reference
- image: "asset:hero-automation"

# Dynamic sourcing hint
- image: "[SEARCH: business team collaboration]"
- image: "[GENERATE: 4-step process diagram]"
```

## Image Source Decision Matrix

| Scenario | Action | Tool |
|----------|--------|------|
| Schema specifies `asset:id` | Use from assets/ | None (direct) |
| Schema specifies file path | Use file directly | None (direct) |
| Logo or headshot needed | Request from user | None |
| Generic business scene | Stock search | `/image search` |
| Abstract concept | AI generation | `/image generate` |
| Process/workflow diagram | AI generation | `/image generate` |
| Data visualization | AI generation | `/image generate` |
| Icon or symbol | AI generation | `/image generate` |
| Image needs brand styling | AI editing | `/image edit` |

## Stock Image Search

### When to Use Search

- Generic business scenarios (meetings, offices, teamwork)
- Nature/abstract backgrounds
- Technology imagery
- People and lifestyle shots

### Search Parameters

```
/image search
├── query: "business team meeting modern office"
├── provider: pexels (or unsplash, pixabay, all)
├── count: 5
├── orientation: landscape (or portrait, square)
├── color: [optional brand color filter]
```

### Orientation by Slide Type

| Slide Type | Recommended Orientation |
|------------|------------------------|
| title (background) | landscape |
| topics-right | portrait or square |
| topics-left | portrait or square |
| team (headshots) | portrait |
| content (full-width) | landscape |
| section-header | landscape |

### Presenting Results

```
Found 5 images for "business team collaboration":

1. [Preview] Modern diverse team in glass office - Pexels
2. [Preview] Startup team brainstorming session - Unsplash
3. [Preview] Professional meeting room discussion - Pixabay
4. [Preview] Tech team working on laptops - Pexels
5. [Preview] Creative collaboration workspace - Unsplash

Select (1-5), 'more' for additional results, or new search terms:
```

## AI Image Generation

### When to Use Generation

- Custom diagrams (process flows, architecture)
- Branded graphics with specific colors
- Abstract concept visualizations
- Icons and symbols
- Images that don't exist as stock photos

### Prompt Construction

Build prompts using brand profile values:

#### Base Structure
```
[Style modifiers] [Subject description],
using [primary_color] as primary with [accent_color] accents,
[background], [additional style notes]
```

#### Prompt Templates

**Process/Flow Diagram:**
```
Clean minimal [N]-step process flow diagram showing [description],
using {{primary_color}} as primary color with {{accent_color}} accents,
white background, professional corporate style, no text labels
```

**Architecture Diagram:**
```
Simple technical architecture diagram illustrating [system],
geometric shapes, using {{primary_color}} for primary elements,
{{secondary_color}} for secondary, clean minimal professional style
```

**Abstract Concept:**
```
Abstract visualization of [concept], modern corporate style,
{{visual_style_keywords}}, using {{primary_color}} and {{accent_color}},
professional business presentation graphic
```

**Icon/Symbol:**
```
Minimal [description] icon, outline style 2px stroke,
{{primary_color}} on white background,
simple clean lines, professional
```

**Data Visualization:**
```
Clean [chart_type] chart showing [data concept],
using {{primary_color}} for primary data, {{accent_color}} for highlights,
minimal style, no text, professional business graphic
```

### Model Selection

The `/image` skill auto-selects models based on content:

| Content Type | Best Model | Why |
|--------------|------------|-----|
| Text/logos | GPT Image 1.5 | Best text rendering |
| 4K/print | Seedream 4.5 | High resolution |
| Fast drafts | FLUX.2 Dev | Cost-effective |
| Photorealistic | FLUX.2 Max | Highest quality |
| Icons/vectors | Recraft V3 | Design-focused |
| Typography | Ideogram V3 | Text handling |

## Image Editing

### When to Use Edit

- Apply brand overlay to stock images
- Add color tinting
- Remove backgrounds
- Resize/crop for slide dimensions
- Upscale low-resolution images

### Edit Operations

| Operation | Use Case | Model |
|-----------|----------|-------|
| brand_overlay | Semi-transparent color layer | Flux Fill |
| brand_tint | Shift colors toward brand palette | Qwen Image Edit |
| background_removal | Remove background, keep subject | BRIA RMBG |
| upscale | Increase resolution | Real-ESRGAN |
| crop | Adjust aspect ratio | N/A (native) |

### Brand Overlay Prompt

```
Apply a semi-transparent {{primary_color}} overlay
at [opacity]% opacity to create brand consistency
```

### Color Tinting Prompt

```
Adjust color balance to complement {{primary_color}},
shifting highlights toward brand palette while maintaining natural appearance
```

## Smart Styling Preferences

### Image Types

| Type | Description | Common Styling |
|------|-------------|----------------|
| header | Full-width slide images | Overlay, tint |
| team | Team member photos | Background removal, border |
| product | Product screenshots | Shadow, frame |
| diagram | Process flows, charts | Brand colors |
| infographic | Data visualizations | Brand colors |
| icon | Small illustrative icons | Brand tint |
| background | Slide backgrounds | Darken, blur, overlay |

### First-Time Preference Collection

```
Stock image selected for [slide name] (header type).

Would you like me to apply brand styling?
  1. Apply brand overlay ({{primary_color}} at 20% opacity)
  2. Apply subtle color tint
  3. Use image as-is

Your choice (1-3): _
```

Then:

```
Should I use this approach for ALL header images? (yes/no): _
```

### Preference Storage

Stored in company-profile.md:

```markdown
## Image Preferences

### Learned Styling Preferences
| Image Type | Auto-Style | Style Rules |
|------------|------------|-------------|
| header | true | overlay, primary_color, 0.2 |
| team | false | (User prefers natural photos) |
| diagram | true | brand_colors |
| icon | pending | (Not yet set) |
```

### Preference Logic

```
check_styling_preference(image_type):
    if preference_exists(image_type):
        if auto_style == true:
            → Apply stored styling automatically
        else:
            → Skip styling (user preference)
    else:
        → Ask first-time question
        → Store preference for future
```

## Proposal Generation Flow

### Step 6.5: Image Sourcing

During proposal generation, after step 6 (Review modifications):

1. **Scan schema for image elements**
   - Identify all `image:` fields
   - Note slide type for each

2. **Categorize image needs**
   ```
   Slide 2 (Solution): image: "[SEARCH: AI automation]"
     → Category: illustrative
     → Suggested: SEARCH

   Slide 4 (Process): image: "[GENERATE: 4-step timeline]"
     → Category: diagram
     → Suggested: GENERATE

   Slide 7 (Team): image: "asset:team-photo"
     → Category: asset
     → Action: Use from library
   ```

3. **Present image plan**
   ```
   Images needed for this proposal:

   Slide 2 (Solution Overview):
     Need: Illustrative image for "AI automation"
     Suggestion: Search stock images

   Slide 4 (Our Process):
     Need: 4-step timeline diagram
     Suggestion: Generate with brand colors (#1E40AF, #F59E0B)

   Slide 7 (The Team):
     Asset: team-photo
     Action: Using ./assets/photos/team.jpg

   Proceed with image sourcing? (yes / customize / skip)
   ```

4. **Execute sourcing**
   - For SEARCH: Present results, get selection
   - For GENERATE: Create image, get approval
   - For assets: Confirm path exists

5. **Apply styling**
   - Check preferences for each image type
   - Apply automatically or ask based on preference

6. **Store final paths**
   - Update schema with resolved image paths
   - Ready for PPTX generation

## Integration with Image Studio

### Invoking Search

```
Use the /image search command:
- Query derived from slide context
- Count: 5 results
- Orientation: Based on slide layout
```

### Invoking Generate

```
Use the /image generate command:
- Prompt constructed with brand values
- Model auto-selected based on content
- Include color specifications
```

### Invoking Edit

```
Use the /image edit command:
- Operation based on styling preference
- Include brand color values
- Specify opacity/strength as needed
```

## Caching and Storage

### Generated Images

- Stored in `.image-studio/output/`
- Naming: `{operation}-{timestamp}.png`
- Referenced in schema with full path

### Downloaded Stock Images

- Stored in `.image-studio/cache/`
- Can be copied to `.proposal-maker/assets/` if reused frequently

### Asset Registration

After using an image multiple times, suggest:

```
This image has been used in 3 proposals.
Would you like to add it to your asset library? (yes/no)
```

If yes, run add-asset workflow.
