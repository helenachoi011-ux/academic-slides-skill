# academic-slides

A [Claude skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) for planning and designing academic presentation slides that an audience can actually follow: conference talks, lab meetings, journal clubs, thesis meetings, and course presentations of a paper.

## Why

AI-generated slides tend to fail in the same ways: text-heavy pages, every slide built from the same grid of equal boxes, summary boxes that repeat the bullets above them, statistics blown up to fill a slide, and no visible structure linking one slide to the next. The audience ends up reading instead of listening, or loses track of where the talk is going.

This skill turns evidence-based advice on slide design, mainly *Ten simple rules for effective presentation slides* (Naegle, 2021), into a working process for Claude. The order of that process matters as much as the rules: most bad slides come from designing pages before the message and structure are clear.

## What it does

Claude works through six stages and checks in with you along the way:

1. **Understand the situation**: audience, duration, setting, output format, template, course requirements.
2. **Agree on the core message**: one sentence the audience should remember, plus the key points. For a paper presentation, your own view is asked for here and kept separate from the authors' claims.
3. **Build the structure**: sections first (following the paper's own section titles where they work), then one title per slide. Navigation slides (outline, dividers, summaries) are added on top of the time budget.
4. **Design each slide**: every slide gets one focal point, at most six elements, and text only as signposts. Claims as titles on result slides, short phrases on orientation slides.
5. **Produce the deck** in your chosen format, with speaker notes and backup slides.
6. **Review** every slide, rendered as images where possible, against a checklist and a list of common AI anti-patterns.

**Output formats:** PowerPoint, LaTeX Beamer, Google Slides, HTML (reveal.js), or a slide-by-slide plan you build yourself.

**Templates:** bring your own university, lab or Overleaf template. The template decides the look; the skill decides content and layout within it. No institutional templates or logos are included in this repository.

## Installation

### Claude (claude.ai and the Claude apps)

1. Download this repository and zip the `academic-slides` folder (the folder itself, with `SKILL.md` inside it).
2. Upload the zip as described in [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

Code execution and file creation need to be enabled for skills to work.

### Claude Code

Copy the `academic-slides` folder to:

- `~/.claude/skills/academic-slides/` to use it in all your projects, or
- `.claude/skills/academic-slides/` inside a repository to use it there.

See [Extend Claude with skills](https://code.claude.com/docs/en/skills) for details.

## Usage

Just ask for slides; the skill is picked up automatically. For example:

> I need to present this paper in my seminar next week, about 20 minutes, for other master's students. Can you help me make the slides? Here's the PDF and our department's PowerPoint template.

> Help me plan a 10-minute Beamer talk on my thesis results for my lab meeting.

Expect questions before anything is generated. Answering them is what makes the result fit your talk.

## Repository structure

```
academic-slides/
├── SKILL.md                    the workflow (six stages)
└── references/
    ├── principles.md           the ten rules and related principles, with reasoning
    ├── visual-design.md        focal point, layout, typography, color, templates
    ├── anti-patterns.md        common failures of AI-generated slides
    └── formats/                notes per output format (pptx, beamer, google-slides, html)
```

## Sources

The rules in this skill are paraphrased and adapted; please read the originals.

- Naegle, K. M. (2021). Ten simple rules for effective presentation slides. *PLoS Computational Biology*, 17(12), e1009554. https://doi.org/10.1371/journal.pcbi.1009554 (CC BY 4.0)
- Alley, M. *The Craft of Scientific Presentations*. Springer. (assertion–evidence approach)
- Mayer, R. E., & Moreno, R. (2003). Nine ways to reduce cognitive load in multimedia learning. *Educational Psychologist*, 38(1), 43–52.
- Phillips, D. J. P. (2014). How to avoid death by PowerPoint. TEDxStockholmSalon.
- Tufte, E. R. (2001). *The Visual Display of Quantitative Information* (2nd ed.). Graphics Press.

## Status and contributing

This is an early version, tested on paper presentations with PowerPoint output. Beamer, Google Slides and HTML output are less tested. Issues and pull requests are welcome, especially examples of where the skill produces slides that are hard to follow.

## License

[MIT](LICENSE) © 2026 Xinyan Cai
