# Offering Format Reference

Offerings are reusable product/service definitions that can be included in proposals.

## File Location

Offerings are stored in `.proposal-maker/offerings/{offering-id}.md`

## Complete File Structure

```yaml
---
offering_id: "ai-chatbot-enterprise"
offering_title: "Enterprise AI Chatbot Solution"
category: "AI/ML Products"
---

# Enterprise AI Chatbot Solution

## Description

A comprehensive conversational AI platform that integrates with your existing
systems to provide 24/7 customer support, reducing response times and
operational costs while improving customer satisfaction.

## Key Features

- Natural language understanding with 95% accuracy
- Multi-language support (40+ languages)
- Seamless CRM and helpdesk integration
- Real-time analytics dashboard
- Custom training on your company's data
- Enterprise-grade security and compliance

## Use Cases

- Customer support automation
- Internal helpdesk queries
- Lead qualification and routing
- Appointment scheduling
- FAQ handling and knowledge base access

## Pricing

| Tier | Monthly Users | Price | Includes |
|------|---------------|-------|----------|
| Starter | Up to 1,000 | $499/mo | Basic features, email support |
| Professional | Up to 10,000 | $1,999/mo | Advanced analytics, phone support |
| Enterprise | Unlimited | Custom | Dedicated success manager, SLA |

*All plans include: 14-day free trial, 99.9% uptime SLA, SOC 2 compliance*

## Implementation Timeline

| Phase | Duration | Activities |
|-------|----------|------------|
| Discovery | Week 1-2 | Requirements gathering, system audit |
| Configuration | Week 3-4 | Integration setup, initial training |
| Testing | Week 5-6 | UAT, performance optimization |
| Launch | Week 7-8 | Go-live, monitoring, handoff |

## Success Metrics

- 80% reduction in first-response time
- 60% decrease in support ticket volume
- 45% improvement in customer satisfaction scores
- ROI typically achieved within 6 months

## Requirements

- API access to existing CRM/helpdesk
- Dedicated project sponsor
- Sample conversation data for training
```

## Frontmatter Fields

| Field | Required | Description |
|-------|----------|-------------|
| `offering_id` | Yes | Unique identifier (hyphen-case) |
| `offering_title` | Yes | Display name of the offering |
| `category` | No | Grouping category for organization |

## Section Guidelines

### Description
- 2-4 sentences maximum
- Lead with the primary benefit
- Mention key differentiators
- Avoid jargon; keep it accessible

### Key Features
- 5-8 bullet points
- Start each with an action verb or benefit
- Include specific numbers where possible
- Order by importance/impact

### Use Cases (Optional)
- 3-5 common applications
- Help clients visualize implementation
- Match to common pain points

### Pricing

Three formats supported:

**Fixed Price:**
```markdown
## Pricing

**One-time implementation:** $15,000
**Annual license:** $5,000/year

*Includes: Setup, training, 1 year support*
```

**Tiered Pricing:**
```markdown
## Pricing

| Tier | Capacity | Price |
|------|----------|-------|
| Basic | X | $Y |
| Pro | X | $Y |
| Enterprise | Custom | Contact us |
```

**Custom/Contact:**
```markdown
## Pricing

Pricing is customized based on:
- Number of users
- Integration complexity
- Support level required

Contact us for a detailed quote.
```

### Implementation Timeline (Optional)
- Use table format for clarity
- Include phases and durations
- Helps set client expectations

### Success Metrics (Optional)
- Include measurable outcomes
- Use percentages and timeframes
- Reference industry benchmarks if available

### Requirements (Optional)
- Technical prerequisites
- Client responsibilities
- Resource commitments

## Creating Offerings from URLs

When using `/output-docs create-offering` with a URL:

1. Claude fetches the page content
2. Extracts relevant information
3. Maps to the offering format
4. Presents for user confirmation

**Extraction priorities:**
- Product/service name → `offering_title`
- Main description → Description section
- Feature lists → Key Features section
- Pricing tables/info → Pricing section
- Timeline/process info → Implementation Timeline

## Using Offerings in Proposals

Reference offerings in schema slides:

```yaml
### Slide 5: Solutions
- **type:** content
- **template_slide:** 5
- **elements:**
  - title: "Proposed Solutions"
  - offerings: ["ai-chatbot-enterprise", "support-package"]
```

Claude will:
1. Load each referenced offering
2. Generate slide content from offering details
3. Adapt tone to match schema's `schema_tone`
4. Create additional slides if needed for multiple offerings
