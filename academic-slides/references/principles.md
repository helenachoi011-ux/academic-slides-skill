# Principles

The core of this skill is the ten rules from Naegle (2021). They are paraphrased here and turned into instructions you can act on; read the original for the full argument and examples. Rules 9 and 10 are about the speaker's preparation, which an AI cannot do for them, so they are translated into things the slides and notes can provide.

## The ten rules

### Scope of a slide

**1. One idea per slide.** Each slide delivers a single central point. Split complex material into pieces, and build large diagrams up over several slides so the audience has seen each part before seeing the whole.
→ In practice: if you cannot name a single focal point and a single claim for a slide, split it.

**2. About one minute per slide.** This is both a planning tool (a 20-minute talk ≈ 20 content slides) and a test: a slide that takes longer to explain holds too much. Frequent new slides also help keep attention.
→ In practice: estimate time per slide in the notes. Navigation slides (dividers, agenda) take seconds and do not count against the budget.

**3. Use the heading for the message.** Write the slide's conclusion as its title, not a label like "Results" or "Background". The title works like a paragraph's topic sentence; the slide body is the evidence.
→ In practice: result, evidence and argument slides get claim titles; reading them in order should tell the story. Orientation slides (opening, outline, concept or method introductions, dividers, summary, discussion) get short noun phrases, because they have no conclusion to state and a forced sentence reads as awkward. For a paper presentation, section names follow the paper's own section titles where they work when spoken.

**4. Only essential content.** Whatever is on the slide, people will look at, so only include what the speaker will actually point to and explain.
→ In practice: for every element, ask "will the speaker mention this?" If not, remove it or move it to a backup slide.

**5. Give credit.** Cite figures, data and others' work on the slide where they appear, in one consistent style and position. Add the citation when the slide is made, not "later". Credits can also make clear who did which part of the work.
→ In practice: a small, consistent credit line on every slide that uses others' material.

### Designing the slide

**6. Use graphics effectively.** Text-only slides should be rare; build slides around a good visual. But one visual per point: a multi-panel paper figure usually becomes one panel per slide. The speaker should introduce each figure verbally (what the axes are, what a point means) before the conclusion.
→ In practice: the notes for any data figure start by explaining how to read it.

**7. Avoid cognitive overload.** Reading and listening compete for the same verbal channel, so full sentences on screen make the audience either read or listen, each badly. Images are processed through a separate channel and can accompany speech. Short text fragments that echo what is said can help retention. Keep the number of elements on a slide to about six (a figure drawn from David JP Phillips's talk on the subject). Templates can add unnecessary elements, so watch for them. Accessibility suggestions: high contrast and plain backgrounds, sans-serif fonts at large sizes, bold rather than italics or underline for emphasis, no all-caps text, color-blind-safe palettes.
→ In practice: see `visual-design.md` for concrete settings.

**8. A distracted listener still gets the point.** People drift off. For each slide ask: if they heard nothing, would they understand the key point from the slide alone? Check also that the level of detail is right — too many experimental details can hide the conclusion.
→ In practice: claim title + one focal visual + one short signpost usually passes this test. Put extra detail in backup slides after the conclusion for Q&A.

### Preparing the talk

**9. Improve through practice.** Practice reveals slides that take too long, slides with non-essential details, missing references, and weak transitions between slides. Transitions — what is said at the end of one slide and the start of the next — keep the story together.
→ In practice (what the AI can do): write notes that end with a transition sentence into the next slide; give a per-slide time estimate; suggest the user rehearse once and report which slides ran long so they can be split.

**10. Prepare for technical problems.** Keep a PDF copy; give videos a backup slide with key frames; avoid animations, which distract, add processing burden for people with visual impairments, and can break on other computers.
→ In practice: always remind the user to export a PDF; use standard fonts (see `visual-design.md`); no fly-in or decorative animations. Building up a diagram is better done with duplicated slides than with animation effects.

## Related principles

These are not part of the ten rules but fit them and are useful when designing slides.

**Assertion–evidence structure** (Michael Alley and colleagues). A slide has a sentence headline stating the assertion, supported by visual evidence rather than bullet lists. This is the default structure for slides that present results or make an argument: it is rules 3 and 6 combined. It is not meant for orientation slides, which have no assertion to make.

**Multimedia learning principles** (Richard Mayer and colleagues; rule 7 draws on this work). Two are especially useful here:
- *Signaling*: cues such as an arrow, a highlight or a single accent color guide attention to what matters. Use them on the focal point only.
- *Coherence*: people learn better when extraneous material — decoration, interesting but irrelevant details — is left out.

**Data-ink** (Edward Tufte). In charts, remove what carries no information: 3D effects, heavy gridlines, redundant legends, background fills. Label data directly instead of using a legend where possible.

**Visible structure.** Not covered by the ten rules, which focus on single slides: an audience that loses track of where a point belongs stops following. Keep the talk's section hierarchy visible with agenda slides, section dividers, recaps and section markers, scaled to the length of the talk (see the table in SKILL.md, stage 3). Short navigation slides are worth their cost.

## Sources

- Naegle, K. M. (2021). Ten simple rules for effective presentation slides. *PLoS Computational Biology*, 17(12), e1009554. https://doi.org/10.1371/journal.pcbi.1009554 (CC BY 4.0)
- Alley, M. *The Craft of Scientific Presentations* (Springer); see also the assertion–evidence approach resources by the same author.
- Mayer, R. E., & Moreno, R. (2003). Nine ways to reduce cognitive load in multimedia learning. *Educational Psychologist*, 38(1), 43–52.
- Phillips, D. J. P. (2014). How to avoid death by PowerPoint. TEDxStockholmSalon.
- Tufte, E. R. (2001). *The Visual Display of Quantitative Information* (2nd ed.). Graphics Press.
