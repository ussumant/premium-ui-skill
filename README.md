# Premium UI Skill for Claude Code

A Claude Code skill that transforms AI-generated UI from "obviously AI" to "intentionally designed." Drop it into any project and Claude will automatically apply premium design tokens, typography pairings, and interaction patterns.

## What This Does

When you ask Claude Code to build UI (prototypes, screens, demos), this skill ensures it:

- **Picks real typography** -- curated Google Fonts pairings instead of Inter/Roboto defaults
- **Uses a proper color system** -- dark/light mode palettes with one accent color at 5 intensity levels
- **Applies consistent spacing** -- a deliberate scale from 4px to 48px, not arbitrary values
- **Follows premium patterns** -- noise textures, score rings, card stacks, contextual gradients
- **Avoids AI tells** -- no purple-to-blue gradients, no pure white backgrounds, no emoji icons

## Before / After

| Without skill | With skill |
|---------------|------------|
| Inter font everywhere | Instrument Serif + Plus Jakarta Sans |
| Pure white `#fff` background | Warm cream `#faf7f1` or deep `#0a0a0a` |
| Random spacing | Deliberate 4-48px scale |
| Same border-radius on everything | Varied radius by element importance |
| Flat checklists | Card stacks with progress dots |

## Installation

### Quick Install (recommended)

```bash
# From your project root (or any directory where you use Claude Code)
mkdir -p .claude/skills
curl -o .claude/skills/premium-ui-system.md https://raw.githubusercontent.com/ussumant/premium-ui-skill/main/premium-ui-system.md
```

### Manual Install

1. Download `premium-ui-system.md` from this repo
2. Place it in your project's `.claude/skills/` directory:
   ```
   your-project/
   └── .claude/
       └── skills/
           └── premium-ui-system.md
   ```

### Global Install (applies to all projects)

```bash
mkdir -p ~/.claude/skills
curl -o ~/.claude/skills/premium-ui-system.md https://raw.githubusercontent.com/ussumant/premium-ui-skill/main/premium-ui-system.md
```

## Usage

Once installed, Claude Code automatically applies the skill when you ask it to build UI. You can also invoke it explicitly:

```
> Build me a dashboard for a fitness app
# Claude will automatically use the premium UI system

> /superdesign -- create a settings page for my app
# Explicit invocation
```

### The 3-Decision Framework

The skill enforces three decisions before any code is written:

1. **Aesthetic Position** -- "This should feel like [Brand A] meets [Brand B]"
2. **Typography Pairing** -- One display font + one body font from curated list
3. **Color Constraint** -- One accent color, everything else is background shades

## What's Included

### Design Tokens
- Dark mode palette (default for premium apps)
- Light mode palette (warm cream, not pure white)
- 4 accent colors with 6 intensity levels each
- Spacing scale (4px to 48px)
- Border radius scale (5px to 32px)
- Typography scale with font pairing recommendations

### Ready-to-Use Patterns
- Noise texture overlay for dark backgrounds
- Time-contextual gradients (morning/midday/evening)
- Score ring component (animated circular progress)
- Card stack with progress dots
- CTA button with glow shadow
- Expandable accordion cards
- Bottom navigation with backdrop blur
- "Do This Now" callout boxes

### Anti-Pattern Guard Rails
The skill explicitly blocks common AI-generated UI mistakes:
- No purple-to-blue gradients
- No Inter/Roboto as sole font
- No pure white backgrounds
- No equal border-radius everywhere
- No flat checklists for daily actions
- No gamification language for serious products

## Adapting to Your Product

The defaults are "warm premium" (health/wellness). Easy overrides:

| Product Type | Display Font | Body Font | Accent | Background |
|-------------|-------------|-----------|--------|------------|
| Health/Wellness | Instrument Serif | Plus Jakarta Sans | Green `#5cb87a` | `#0a0a0a` / `#faf7f1` |
| Fintech | Space Grotesk / Syne | General Sans / Switzer | Blue `#5a8fd4` | `#0a0a0a` / `#fafafa` |
| Creative | Recoleta / Fraunces | Outfit | Amber `#e0a84a` | Warmer tones |
| Editorial | Playfair Display | DM Sans | Minimal | Restrained |

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI installed
- No other dependencies -- the skill is a single markdown file

## License

MIT
