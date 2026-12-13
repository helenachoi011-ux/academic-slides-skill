---
name: academic-slides
description: Plan and design academic presentation slides that an audience can actually follow — conference talks, lab meetings, journal clubs, thesis meetings, and course presentations of a paper. Works through the content with the user step by step (core message, structure, slide-by-slide design) before producing anything, then outputs to PowerPoint, LaTeX Beamer, Google Slides or HTML. Use this skill whenever the user wants to make, plan, restructure or review slides, a deck or a presentation about a paper, a research project or a course topic, even if they don't name this skill or a file format.
---

# Academic Slides

Slides in an academic talk exist to help a **listening** audience follow a speaker. They are not a document to be read, and they are not a showcase of layout. Most problems with AI-generated slides come from forgetting this: text-heavy pages, every slide built from the same grid of equal boxes, summary boxes that repeat what the bullets above already said, and no visible structure linking one slide to the next. The audience ends up reading instead of listening, or loses track of where the talk is going.

This skill turns the slide-design advice in Naegle (2021), *Ten simple rules for effective presentation slides*, together with related work on multimedia learning and visual design, into a working process. The order of the process matters as much as the rules: most bad slides are the result of designing pages before the message and structure are clear.

## How to work with the user

Work in the six stages below, and **stop for the user's confirmation at the end of stages 1–4**. Keep each checkpoint message short: show what you propose, ask only what you need, and offer a sensible default for every question so the user can simply say "ok". Confirming early is cheaper than rebuilding a finished deck.

If the user explicitly asks to skip the back-and-forth, compress the stages, but still state your assumptions (audience, duration, core message, structure) at the top of your output so they can correct them.

Reply in the user's language; write slide content in the language the talk will be given in.

---

## Stage 1 — Understand the situation

Read whatever material the user provided (paper, notes, draft slides). Then ask, in one message, whatever of the following is still unknown:

1. **Audience**: classmates, a lab, specialists in the field, a mixed or general audience? This decides how much background the first slides need.
2. **Duration**, and whether there is a Q&A afterwards.
3. **Setting**: course presentation of someone else's paper, a talk about the user's own work, a thesis or committee meeting, a conference.
4. **Output format**: PowerPoint, LaTeX Beamer, Google Slides, HTML, or only a slide-by-slide plan they will build themselves. Ask this now, not at the end — the format limits which layouts are realistic.
5. **Template**: a university, lab or Overleaf template they must or want to use. If so, ask them to share the file or the theme name.
6. **Must-haves**: anything the course or occasion requires (e.g. own critique, discussion questions, a specific section).

## Stage 2 — Agree on the core message

Before any structure, write down:

- **The one sentence** the audience should remember if they remember nothing else.
- **Two to four key points** that support it.

For a presentation of someone else's paper, keep two things visibly apart from here on: **what the authors claim** and **what the presenter thinks** (evaluation, limitations, open questions). Courses usually expect the second, and mixing them confuses the audience.

**Ask for the presenter's own view now**, not later: what they found convincing or weak, what they want to criticise or discuss. Their opinions are content only they can supply, and asking at this stage means the structure can be built around them. You may offer a few starting points drawn from the paper (e.g. its own stated limitations), but they are suggestions for the user to accept, reject or replace. If the user does not give a view and you have to draft one, mark every drafted opinion clearly as a draft — in the outline, on the slide specs and in the speaker notes — so it is never presented as the speaker's own position by accident.

Confirm with the user.

## Stage 3 — Build the structure and storyline

Plan on two levels, and confirm the first before working on the second.

**Level 1 – sections.** Decide the talk's hierarchy of sections and subsections. Keep a clear logical hierarchy — the audience must always be able to tell where a point belongs.

- **When presenting a paper, use the paper's own section titles by default**, as long as they are clear when spoken. The audience may have read the paper or will look it up afterwards, and matching names let them connect the two. Do not rephrase sections into clever framings (questions, slogans) just to sound engaging; that makes the talk harder to map onto the paper.
- Adapt the *amount* of material per section freely — a long related-work section may need one slide, a method detail in the appendix may need three — and add sections the talk needs but the paper lacks (e.g. the presenter's critique, discussion questions).
- Rename a section only when the paper's title does not work for a talk (too long, too technical, or merged with another section), and tell the user which titles you changed and why.

**Level 2 – slides.** Under each section, list the slide titles. Choose the title type by what the slide does:

- **Result, evidence and argument slides → a claim**: a short statement of what the slide shows ("Errors cluster in low-frequency words", not "Results"). This is where the assertion–evidence structure belongs.
- **Orientation slides → a short noun phrase**: opening, motivation, outline, introducing a concept, describing a dataset or method, section dividers, summary, discussion. These slides have no conclusion to state, and a forced sentence reads as awkward ("Psych-101" or "Model overview" is clearer than a sentence about them).

Titles are for the audience. They must never carry your planning voice or a commentary on the talk itself ("Five questions, then my view", "So far: …", "…, as it should"). Reading the result titles in order should tell the story; the phrase titles show where you are.

**Slide budget.** Count about one minute per *content* slide, so the number of content slides is roughly the number of minutes. Navigation slides (dividers, agenda, recaps) take only seconds, so add them on top of the budget instead of cutting content to make room. More slides are fine when they make the talk easier to follow; what matters is that the audience can follow and the speaker can explain.

**Navigation.** Choose how the audience will keep track of where they are. Scale it to the length and depth of the talk rather than using every device:

| Talk | Suggested navigation |
|---|---|
| Short (≲10 min), flat structure | Spoken transitions; at most a one-line roadmap at the start |
| Medium (10–25 min) | Agenda at the start, a short divider slide (one or two sentences) at each section |
| Long or deeply nested (25 min +) | Agenda repeated at each section with the current one highlighted, recap slide after major sections, a small section marker on each slide |

Mark navigation slides explicitly in the outline so the user can see them. Confirm with the user.

## Stage 4 — Design each slide

Read `references/principles.md` and `references/visual-design.md` before this stage. Then produce a spec for each slide in this form:

```
Slide 8 · Results (2/3) · content · result slide
Title:       Errors cluster in low-frequency words
Focal point: bar chart of error rate by frequency band (paper Fig. 3b, cropped)
Supporting:  label on the lowest band: "4× higher"
On-slide text: —
Credit:      Smith et al. (2024), Fig. 3b
Notes:       This chart shows error rate per frequency band … → "So the obvious question is whether more data fixes this."
Time:        ~50 s
```

The most important line is **Focal point**: name the one element the eye should land on first, then design everything else to support it. Specific guidance:

- **One idea per slide.** If a slide needs two focal points, it is two slides. Build complex diagrams up across several slides instead of showing them whole at once.
- **Figures over text.** Almost every content slide should be built around a visual. For a paper, reuse the paper's own figures — one panel per slide, cropped, with a credit line. Check whether the figure's text (axis labels, legends) will be readable when projected; paper figures are made for print and often are not. If a simple chart (a few bars, a few lines) is unreadable and the paper's text or tables state the exact values, rebuild it as a native chart from those stated values, keep the visual coding the paper uses (e.g. the same color for the same model), credit the source, and put the original figure in the backup slides. **Never read values off a figure by eye, never redraw a data figure from memory, and never invent numbers.** If a needed diagram does not exist, describe it and propose a simple version for the user to approve.
- **Numbers need context.** A number means something only next to what it is compared with, or next to the evidence it summarises. Show key numbers inside a comparison (a chart, a before/after) or as a label on the visual they belong to. Do not give a single statistic its own slide in huge type: the audience sees a number without knowing whether it is large or small, and the talk loses its thread. A statistic supports the claim of the slide it belongs on; merge it there.
- **Text as signposts.** Short fragments that echo what the speaker says, never full paragraphs the audience has to read while listening. A short line restating the slide's key point is fine; a long box repeating the content above it is not.
- **Six elements or fewer** per slide, counting every text block, image, label and decorative shape.
- **Credits** go in one consistent small spot on every slide that uses someone else's work.
- **Notes** end with a transition sentence that leads into the next slide.
- **Details for Q&A** go to backup slides after the conclusion, not onto the main slides.

Show the specs for the **first section (plus the opening slides) as a sample** and ask for feedback. Then ask whether the user wants to confirm the remaining sections one by one or let you design the rest in the same way and go straight to stage 5. Many users only want to check the style once. Either way, stop for any slide whose content depends on the user (e.g. their own opinion, a diagram that does not exist yet).

## Stage 5 — Produce the deck

Read the reference for the chosen format and follow it:

- PowerPoint → `references/formats/pptx.md`
- LaTeX Beamer → `references/formats/beamer.md`
- Google Slides → `references/formats/google-slides.md`
- HTML → `references/formats/html.md`

If another skill or tool is used to produce the file (e.g. a PowerPoint generator with its own design advice), use it for the file mechanics only. Where its design recommendations conflict with this skill — minutes per slide, font sizes, decorative icons, card grids, "every slide needs an icon" — follow this skill.

If the user has a template, the template decides the look (colors, fonts, logo, title page); this skill decides content and layout within it. If the current environment cannot produce the chosen format, deliver the slide-by-slide plan from stage 4 as a clean document the user can build from, and say so plainly.

Deliver along with the deck: speaker notes, backup slides, and a reminder to export a PDF copy as a fallback.

## Stage 6 — Review

**Render the deck to images whenever the environment allows it, and look at every slide.** Many problems are invisible in code and obvious in a picture: cropped or mis-cropped figures, stray chart titles, overlapping text, unreadable figure labels, missing page numbers. Then check every slide against `references/anti-patterns.md` and the checklist below, fix what you can, and list for the user anything that needs their decision (including any drafted opinions still marked as drafts).

- Is the title the right type (claim for results and arguments, phrase for orientation slides), free of planning voice and commentary? Does everything on the slide support it?
- Are the outline and section names recognisable from the paper?
- Is every number shown with its comparison or on the visual it belongs to?
- Would someone who heard nothing still get the main point from the slide alone?
- Is there one clear focal point? If the deck can be rendered to images, look at each slide shrunk or blurred: the first thing that stands out should be the intended focal point.
- Six elements or fewer, text in fragments, readable size?
- Can it be presented in about a minute?
- Is it clear where in the structure this slide sits, and does the previous slide lead into it?
- Credits present? Colors still distinguishable for color-blind viewers?

## Reference files

- `references/principles.md` — the ten rules and related principles, with the reasoning behind each. Read before stage 4.
- `references/visual-design.md` — focal point and layout, typography, color, accessibility, working with templates. Read before stage 4.
- `references/anti-patterns.md` — common failures of AI-generated slides. Read before stage 6.
- `references/formats/` — one file per output format. Read only the one you need, in stage 5.
