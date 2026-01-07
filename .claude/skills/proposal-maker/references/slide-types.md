# Slide Types Reference

Common slide types and their typical elements for schema creation.

## Title Slides

### `title`
Primary opening slide for the presentation.

**Typical Elements:**
- `title` - Main presentation title
- `subtitle` - Client name, date, or tagline
- `logo` - Client or company logo
- `date` - Proposal date

**Best for:** First slide, major section openers

### `section-header`
Section divider slide.

**Typical Elements:**
- `section_title` - Section name
- `section_number` - Optional numbering

**Best for:** Dividing major sections in longer proposals

---

## Content Slides

### `content`
General purpose single-content slide.

**Typical Elements:**
- `title` - Slide title
- `body` - Main content (paragraph or bullets)
- `image` - Illustrative image
 

**Best for:** Executive summary, problem statements, descriptions

### `two-column`
Side-by-side content areas.

**Typical Elements:**
- `title` - Slide title
- `left_content` - Left column content
- `right_content` - Right column content

**Best for:** Comparisons, before/after, pros/cons

### `topics-right`
Image on left, text content on right.

**Typical Elements:**
- `title` - Slide title
- `image` - Left-side image/diagram
- `body` - Right-side bullet points or text

**Best for:** Solution overviews, feature highlights with visuals

### `topics-left`
Text content on left, image on right.

**Typical Elements:**
- `title` - Slide title
- `body` - Left-side bullet points or text
- `image` - Right-side image/diagram

**Best for:** Alternative to topics-right for visual variety

---

## Data Slides

### `table`
Tabular data presentation.

**Typical Elements:**
- `title` - Slide title
- `table` - Data table
- `footnote` - Optional notes below table

**Best for:** Comparison matrices, specifications, simple pricing

### `chart`
Data visualization slide.

**Typical Elements:**
- `title` - Slide title
- `chart_data` - Chart values and labels
- `chart_type` - bar, line, pie, etc.
- `legend` - Chart legend

**Best for:** Metrics, trends, ROI projections

### `comparison`
Feature or option comparison.

**Typical Elements:**
- `title` - Slide title
- `column_headers` - Option names
- `comparison_rows` - Feature rows with checkmarks/values

**Best for:** Package comparisons, competitive analysis

---

## Process Slides

### `timeline`
Sequential process or project timeline.

**Typical Elements:**
- `title` - Slide title
- `timeline_items` - List of phases with durations

**Best for:** Project phases, implementation roadmap

### `steps`
Numbered process steps.

**Typical Elements:**
- `title` - Slide title
- `step_items` - Numbered list of steps

**Best for:** Methodology, how-it-works explanations

### `roadmap`
Long-term planning visualization.

**Typical Elements:**
- `title` - Slide title
- `phases` - Major milestones over time
- `timeframe` - Overall duration

**Best for:** Multi-phase projects, strategic plans

---

## Special Slides

### `pricing`
Pricing and investment summary.

**Typical Elements:**
- `title` - Slide title
- `pricing_table` - Tiers or line items
- `total` - Total investment
- `terms` - Payment terms, validity

**Best for:** Investment summary, package pricing

### `team`
Team member introductions.

**Typical Elements:**
- `title` - Slide title
- `team_members` - List with photo, name, role, bio

**Best for:** Meet the team, key personnel

### `testimonial`
Client testimonial or quote.

**Typical Elements:**
- `quote` - Testimonial text
- `attribution` - Client name and title
- `logo` - Client company logo

**Best for:** Social proof, credibility building

### `case-study`
Brief client success story.

**Typical Elements:**
- `title` - Client name or project
- `challenge` - Problem faced
- `solution` - What was done
- `results` - Measurable outcomes
- `logo` - Client logo

**Best for:** Demonstrating relevant experience

### `closing`
Call to action and next steps.

**Typical Elements:**
- `title` - "Next Steps" or similar
- `next_steps` - Action items list
- `contact` - Contact information

**Best for:** Final slide, clear call to action

### `thank-you`
Simple closing slide.

**Typical Elements:**
- `title` - "Thank You" or closing message
- `contact` - Contact information
- `logo` - Company logo

**Best for:** Alternative to detailed closing

---

## Slide Type Selection Guide

| Content Type | Recommended Slide Type |
|--------------|------------------------|
| Opening | `title` |
| Summary points | `content` |
| Problem/solution | `content` or `two-column` |
| Feature with diagram | `topics-right` or `topics-left` |
| Data comparison | `table` or `comparison` |
| Metrics/trends | `chart` |
| Project phases | `timeline` |
| How we work | `steps` |
| Costs | `pricing` |
| Team intro | `team` |
| Client quote | `testimonial` |
| Past work | `case-study` |
| Final slide | `closing` or `thank-you` |

## Mapping to Template Slides

When analyzing a template, map layouts to these types:

1. Check layout name for hints ("Title Slide", "Two Content", etc.)
2. Count content placeholders (1 = content, 2 = two-column, etc.)
3. Look for picture placeholders (topics-right/left)
4. Check for table/chart placeholders
5. Identify based on typical usage position

Store the mapping in the schema's `template_slide` field to reference the correct template layout.

If you don't find a matching template slide, edit slide-types.md to add a new type in a Custom section.
