# PM Skills for Antigravity

**65 product management skills and 36 workflows** for [Antigravity](https://github.com/anthropics/antigravity) — ported and adapted from [phuryn/pm-skills](https://github.com/phuryn/pm-skills) by Paweł Huryn.

From discovery to strategy, execution, launch, and growth. Each skill encodes a proven PM framework (Teresa Torres, Marty Cagan, Alberto Savoia, and more) and walks you through it step by step.

---

## Quick Start

```
/pm-discover AI-powered meeting summarizer for remote teams
/pm-write-prd Smart notification system that reduces alert fatigue
/pm-strategy B2B project management tool for agencies
```

---

## Installation

### Option 1: Copy into your Antigravity workspace (recommended)

```powershell
# Clone this repo
git clone https://github.com/<your-username>/pm-skills-4-antigravity.git /tmp/pm-skills

# Copy skills into your .agent/skills/ directory
Copy-Item /tmp/pm-skills/skills/pm-* <your-workspace>/.agent/skills/ -Recurse

# Copy workflows into your .agent/workflows/ directory
Copy-Item /tmp/pm-skills/workflows/pm-*.md <your-workspace>/.agent/workflows/
```

### Option 2: Manual copy

1. Copy the contents of `skills/` into your `.agent/skills/` directory
2. Copy the contents of `workflows/` into your `.agent/workflows/` directory

That's it. Skills are automatically detected by Antigravity when relevant. Workflows are invoked with `/pm-<name>`.

---

## How It Works

### Skills vs. Workflows

| Concept | What it is | How to use |
|---------|-----------|-----------|
| **Skills** | Domain knowledge and frameworks that Antigravity loads contextually | Automatic — just describe your task and relevant skills activate |
| **Workflows** | Step-by-step guided processes invoked via slash commands | Manual — type `/pm-discover`, `/pm-write-prd`, etc. |

### Skills are building blocks

Each skill gives Antigravity domain knowledge, analytical frameworks, or structured templates for a specific PM task. Skills are loaded automatically when relevant to your conversation — no explicit invocation needed.

If you want to force a specific skill, reference it by name:
> "Use the `product-strategy` skill to analyze this market"

### Workflows chain skills together

Workflows are multi-step guided processes that chain skills into end-to-end workflows. For example, `/pm-discover` chains: brainstorm-ideas → identify-assumptions → prioritize-assumptions → brainstorm-experiments → create discovery plan.

Workflows are designed to flow into each other. After any workflow completes, it suggests relevant next workflows.

---

## Directory Structure

```
pm-skills-4-antigravity/
├── README.md
├── LICENSE
├── skills/                          # 8 parent folders, 65 sub-skills
│   ├── pm-product-discovery/        # 13 skills
│   │   ├── SKILL.md                 # Parent index
│   │   ├── brainstorm-ideas-existing/SKILL.md
│   │   ├── brainstorm-ideas-new/SKILL.md
│   │   ├── brainstorm-experiments-existing/SKILL.md
│   │   ├── brainstorm-experiments-new/SKILL.md
│   │   ├── identify-assumptions-existing/SKILL.md
│   │   ├── identify-assumptions-new/SKILL.md
│   │   ├── prioritize-assumptions/SKILL.md
│   │   ├── prioritize-features/SKILL.md
│   │   ├── analyze-feature-requests/SKILL.md
│   │   ├── opportunity-solution-tree/SKILL.md
│   │   ├── interview-script/SKILL.md
│   │   ├── summarize-interview/SKILL.md
│   │   └── metrics-dashboard/SKILL.md
│   ├── pm-product-strategy/         # 12 skills
│   │   ├── SKILL.md
│   │   └── ...
│   ├── pm-execution/                # 15 skills
│   │   ├── SKILL.md
│   │   └── ...
│   ├── pm-market-research/          # 7 skills
│   │   ├── SKILL.md
│   │   └── ...
│   ├── pm-data-analytics/           # 3 skills
│   │   ├── SKILL.md
│   │   └── ...
│   ├── pm-go-to-market/             # 6 skills
│   │   ├── SKILL.md
│   │   └── ...
│   ├── pm-marketing-growth/         # 5 skills
│   │   ├── SKILL.md
│   │   └── ...
│   └── pm-toolkit/                  # 4 skills
│       ├── SKILL.md
│       └── ...
└── workflows/                       # 36 workflow files
    ├── pm-discover.md
    ├── pm-brainstorm.md
    ├── pm-write-prd.md
    ├── pm-strategy.md
    └── ... (32 more)
```

---

## Available Skills & Workflows

### 🔍 Product Discovery (13 skills, 5 workflows)

Skills for ideation, assumption testing, experiments, interviews, and metrics.

| Skill | Description |
|-------|-------------|
| `brainstorm-ideas-existing` | Multi-perspective ideation for existing products (PM, Designer, Engineer) |
| `brainstorm-ideas-new` | Ideation for new products in initial discovery |
| `brainstorm-experiments-existing` | Design experiments to test assumptions for existing products |
| `brainstorm-experiments-new` | Design lean startup pretotypes for new products (Alberto Savoia) |
| `identify-assumptions-existing` | Identify risky assumptions across Value, Usability, Viability, and Feasibility |
| `identify-assumptions-new` | Identify risky assumptions across 8 risk categories |
| `prioritize-assumptions` | Prioritize assumptions using an Impact × Risk matrix |
| `prioritize-features` | Prioritize a feature backlog based on impact, effort, risk, and strategic alignment |
| `analyze-feature-requests` | Analyze and categorize customer feature requests by theme and strategic fit |
| `opportunity-solution-tree` | Build an Opportunity Solution Tree (Teresa Torres) |
| `interview-script` | Create a structured customer interview script with JTBD probing questions |
| `summarize-interview` | Summarize an interview transcript into JTBD, satisfaction signals, and action items |
| `metrics-dashboard` | Design a product metrics dashboard with North Star, input metrics, and alert thresholds |

| Workflow | Description |
|----------|-------------|
| `/pm-discover` | Full discovery cycle: ideation → assumptions → prioritization → experiments |
| `/pm-brainstorm` | Multi-perspective ideation (`ideas\|experiments` × `existing\|new`) |
| `/pm-triage-requests` | Analyze and prioritize a batch of feature requests |
| `/pm-interview` | Prepare an interview script or summarize a transcript (`prep\|summarize`) |
| `/pm-setup-metrics` | Design a product metrics dashboard |

**Examples:**
```
/pm-discover AI-powered meeting summarizer for remote teams
/pm-brainstorm experiments existing — We need to reduce churn in onboarding
/pm-interview prep — Interviewing enterprise buyers about procurement workflow
```

---

### 🎯 Product Strategy (12 skills, 5 workflows)

Strategy, vision, business models, pricing, and macro environment analysis.

| Skill | Description |
|-------|-------------|
| `product-strategy` | Comprehensive 9-section Product Strategy Canvas (vision → defensibility) |
| `startup-canvas` | Startup Canvas combining Product Strategy + Business Model |
| `product-vision` | Craft an inspiring, achievable, and emotional product vision |
| `value-proposition` | 6-part JTBD value proposition |
| `lean-canvas` | Lean Canvas business model for startups |
| `business-model` | Business Model Canvas with all 9 building blocks |
| `monetization-strategy` | Brainstorm 3–5 monetization strategies with validation experiments |
| `pricing-strategy` | Pricing models, competitive analysis, willingness-to-pay |
| `swot-analysis` | SWOT analysis with actionable recommendations |
| `pestle-analysis` | Macro environment: Political, Economic, Social, Technological, Legal, Environmental |
| `porters-five-forces` | Competitive forces analysis |
| `ansoff-matrix` | Growth strategy mapping across markets and products |

| Workflow | Description |
|----------|-------------|
| `/pm-strategy` | Create a complete 9-section Product Strategy Canvas |
| `/pm-business-model` | Explore business models (`lean\|full\|startup\|value-prop\|all`) |
| `/pm-value-proposition` | Design a value proposition using the 6-part JTBD template |
| `/pm-market-scan` | Macro environment analysis: SWOT + PESTLE + Porter's + Ansoff |
| `/pm-pricing` | Design a pricing strategy with competitive analysis |

**Examples:**
```
/pm-strategy B2B project management tool for agencies
/pm-business-model startup — AI writing tool for non-native speakers
/pm-market-scan SaaS competitive landscape for developer tools
```

---

### ⚙️ Execution (15 skills, 10 workflows)

Day-to-day PM: PRDs, OKRs, roadmaps, sprints, retros, and more.

| Skill | Description |
|-------|-------------|
| `create-prd` | Comprehensive 8-section PRD template |
| `brainstorm-okrs` | Team-level OKRs aligned with company objectives |
| `outcome-roadmap` | Transform a feature list into an outcome-focused roadmap |
| `sprint-plan` | Sprint planning with capacity estimation and risk identification |
| `retro` | Structured sprint retrospective facilitation |
| `release-notes` | User-facing release notes from tickets, PRDs, or changelogs |
| `pre-mortem` | Risk analysis with Tigers/Paper Tigers/Elephants classification |
| `stakeholder-map` | Power × Interest grid with tailored communication plan |
| `summarize-meeting` | Meeting transcript → decisions + action items |
| `user-stories` | User stories following the 3 C's and INVEST criteria |
| `job-stories` | Job stories: When [situation], I want to [motivation], so I can [outcome] |
| `wwas` | Product backlog items in Why-What-Acceptance format |
| `test-scenarios` | Test scenarios: happy paths, edge cases, error handling |
| `dummy-dataset` | Realistic dummy datasets as CSV, JSON, SQL, or Python |
| `prioritization-frameworks` | Reference guide to 9 prioritization frameworks |

| Workflow | Description |
|----------|-------------|
| `/pm-write-prd` | Create a PRD from a feature idea or problem statement |
| `/pm-plan-okrs` | Brainstorm team-level OKRs |
| `/pm-transform-roadmap` | Convert a feature-based roadmap into outcome-focused |
| `/pm-sprint` | Sprint lifecycle (`plan\|retro\|release`) |
| `/pm-pre-mortem` | Pre-mortem risk analysis on a PRD or launch plan |
| `/pm-meeting-notes` | Summarize a meeting transcript into structured notes |
| `/pm-stakeholder-map` | Map stakeholders and create a communication plan |
| `/pm-write-stories` | Break features into backlog items (`user\|job\|wwa`) |
| `/pm-test-scenarios` | Generate test scenarios from user stories |
| `/pm-generate-data` | Create realistic dummy datasets |

**Examples:**
```
/pm-write-prd Smart notification system that reduces alert fatigue
/pm-sprint retro — Here are the notes from our last sprint
/pm-write-stories job — Break down the "team dashboard" feature
```

---

### 📊 Market Research (7 skills, 3 workflows)

Personas, journey maps, market sizing, competitor analysis, and feedback analysis.

| Skill | Description |
|-------|-------------|
| `user-personas` | Create refined user personas from research data |
| `market-segments` | Identify 3–5 customer segments with demographics, JTBD, and product fit |
| `user-segmentation` | Segment users from feedback data based on behavior and needs |
| `customer-journey-map` | End-to-end journey map with stages, touchpoints, emotions, and pain points |
| `market-sizing` | TAM, SAM, SOM with top-down and bottom-up approaches |
| `competitor-analysis` | Competitor strengths, weaknesses, and differentiation opportunities |
| `sentiment-analysis` | Sentiment analysis and theme extraction from user feedback |

| Workflow | Description |
|----------|-------------|
| `/pm-research-users` | Build personas, segment users, and map the customer journey |
| `/pm-competitive-analysis` | Analyze the competitive landscape |
| `/pm-analyze-feedback` | Sentiment analysis and segment insights from user feedback |

**Examples:**
```
/pm-research-users We have interview data from 12 users of our fitness app
/pm-competitive-analysis Figma competitors in the design tool space
/pm-analyze-feedback Here's 200 NPS responses from Q4 [attach file]
```

---

### 📈 Data Analytics (3 skills, 3 workflows)

SQL generation, cohort analysis, and A/B test analysis.

| Skill | Description |
|-------|-------------|
| `sql-queries` | Generate SQL from natural language (BigQuery, PostgreSQL, MySQL) |
| `cohort-analysis` | Retention curves, feature adoption, and engagement trends by cohort |
| `ab-test-analysis` | Statistical significance, sample size validation, ship/extend/stop recs |

| Workflow | Description |
|----------|-------------|
| `/pm-write-query` | Generate SQL queries from natural language |
| `/pm-analyze-cohorts` | Cohort analysis on user engagement data |
| `/pm-analyze-test` | Analyze A/B test results |

**Examples:**
```
/pm-write-query Show me monthly active users by country for Q4 2025 (BigQuery)
/pm-analyze-test Here are the results from our checkout flow A/B test [attach CSV]
```

---

### 🚀 Go-to-Market (6 skills, 3 workflows)

GTM strategy, beachhead segments, ICPs, growth loops, and battlecards.

| Skill | Description |
|-------|-------------|
| `gtm-strategy` | Full GTM strategy: channels, messaging, success metrics, and launch plan |
| `beachhead-segment` | Identify the first beachhead market segment |
| `ideal-customer-profile` | ICP with demographics, behaviors, JTBD, and needs |
| `growth-loops` | Design sustainable growth loops (flywheels) |
| `gtm-motions` | Evaluate GTM motions and tools (product-led, sales-led, etc.) |
| `competitive-battlecard` | Sales-ready battlecard with objection handling and win strategies |

| Workflow | Description |
|----------|-------------|
| `/pm-plan-launch` | Full GTM strategy from beachhead to launch plan |
| `/pm-growth-strategy` | Design growth loops and evaluate GTM motions |
| `/pm-battlecard` | Create a competitive battlecard |

**Examples:**
```
/pm-plan-launch AI code review tool targeting mid-size engineering teams
/pm-battlecard Our CRM vs Salesforce for the SMB market
```

---

### 📣 Marketing & Growth (5 skills, 2 workflows)

Marketing ideas, positioning, value proposition statements, product naming, and North Star metrics.

| Skill | Description |
|-------|-------------|
| `marketing-ideas` | Creative, cost-effective marketing ideas with channels and messaging |
| `positioning-ideas` | Product positioning differentiated from competitors |
| `value-prop-statements` | Value proposition statements for marketing, sales, and onboarding |
| `product-name` | Product name brainstorming aligned to brand values and audience |
| `north-star-metric` | North Star Metric + input metrics with business game classification |

| Workflow | Description |
|----------|-------------|
| `/pm-market-product` | Brainstorm marketing ideas, positioning, value props, and product names |
| `/pm-north-star` | Define your North Star Metric and supporting input metrics |

**Examples:**
```
/pm-market-product B2B analytics dashboard for e-commerce managers
/pm-north-star Two-sided marketplace connecting freelancers with clients
```

---

### 🛠️ PM Toolkit (4 skills, 5 workflows)

Resume review, legal documents, and proofreading.

| Skill | Description |
|-------|-------------|
| `review-resume` | PM resume review and tailoring against 10 best practices |
| `draft-nda` | Non-Disclosure Agreement with jurisdiction-appropriate clauses |
| `privacy-policy` | Privacy policy covering GDPR/CCPA compliance |
| `grammar-check` | Grammar, logic, and flow checking with targeted fixes |

| Workflow | Description |
|----------|-------------|
| `/pm-review-resume` | Comprehensive PM resume review |
| `/pm-tailor-resume` | Tailor a resume to a specific job description |
| `/pm-draft-nda` | Draft an NDA |
| `/pm-privacy-policy` | Draft a privacy policy |
| `/pm-proofread` | Check grammar, logic, and flow |

---

## Workflow Chaining Guide

Workflows are designed to flow naturally from one to the next. Here are recommended sequences:

### New Product Discovery → Launch

```
/pm-discover     → ideation + assumption testing + experiments
/pm-strategy     → product strategy canvas
/pm-write-prd    → requirements document
/pm-plan-okrs    → objectives and key results
/pm-plan-launch  → go-to-market plan
/pm-north-star   → success metrics
```

### Feature Development Cycle

```
/pm-brainstorm ideas existing  → generate feature ideas
/pm-write-prd                  → spec the chosen feature
/pm-write-stories              → break into user stories
/pm-sprint plan                → plan the sprint
/pm-sprint retro               → run the retrospective
/pm-sprint release             → write release notes
```

### Market Entry Analysis

```
/pm-competitive-analysis  → understand the landscape
/pm-market-scan            → macro environment (SWOT + PESTLE + Porter's)
/pm-research-users         → personas + journey maps
/pm-strategy               → product strategy
/pm-pricing                → pricing strategy
/pm-plan-launch            → GTM plan
```

### User Research → Product Decisions

```
/pm-interview prep        → design interview script
/pm-interview summarize   → extract insights from transcript
/pm-research-users        → build personas + segments
/pm-analyze-feedback      → sentiment analysis
/pm-discover              → use insights for discovery
```

---

## Skill Format

Each skill follows the [Universal Skill Format](https://github.com/anthropics/antigravity) with YAML frontmatter:

```yaml
---
name: skill-name
description: "What the skill does and when to use it."
---

# Skill Title

## Instructions
[Step-by-step guidance]

## Output Format
[Template or structure]
```

---

## Credits

- **Original skills**: [Paweł Huryn](https://www.productcompass.pm) — [pm-skills](https://github.com/phuryn/pm-skills)
- **Ported for Antigravity by**: Antigravity agent
- **Frameworks sourced from**: Teresa Torres (*Continuous Discovery Habits*), Marty Cagan (*INSPIRED*, *TRANSFORMED*), Alberto Savoia (*The Right It*), Dan Olsen (*The Lean Product Playbook*), Roger L. Martin (*Playing to Win*), Ash Maurya (*Running Lean*), Strategyzer (*Business Model Generation*, *Value Proposition Design*), Christina Wodtke (*Radical Focus*), Anthony W. Ulwick (*Jobs to Be Done*), Alistair Croll & Benjamin Yoskovitz (*Lean Analytics*), Sean Ellis (*Hacking Growth*), Maja Voje (*Go-To-Market Strategist*)

## License

MIT — see [LICENSE](LICENSE)
