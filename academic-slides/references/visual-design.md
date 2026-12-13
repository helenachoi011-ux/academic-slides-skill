# Visual design

## Focal point and layout

A slide needs a center of gravity: one element the eye lands on first. Layouts where everything has the same visual weight — a grid of equal boxes, two symmetric columns, content spread edge to edge — give the eye no starting point, so attention scatters and nothing stands out. Neatness and symmetry are not the goal; a clear hierarchy is.

How to create a focal point:

- **Size contrast.** The focal element is clearly larger than everything else. A figure taking about two thirds of the slide with two or three words beside it is a typical good layout.
- **One accent color.** Use a strong color only on the focal point (a highlighted bar, a key number, an arrow). Everything else stays neutral.
- **White space on purpose.** Empty space pushes the eye toward what is there. Do not fill the slide because space is available.
- **Group with spacing and alignment, not boxes.** Borders and filled cards are extra visual elements; use proximity to show what belongs together.
- **Asymmetry is fine.** A large element on one side and a small one on the other usually reads better than a balanced split.

The focal point is the element that carries the slide's point, not simply the biggest one. Making something huge only works if the audience already knows why it matters. A number in giant type with nothing to compare it to is a classic failure: it grabs the eye and then leaves the viewer asking "so what?". Show numbers inside a comparison or as labels on the visual they summarise.

Asymmetry is not disorder. Elements still align to a few consistent edges and keep consistent margins from slide to slide; what is dropped is the urge to balance and fill.

Vary layouts by content. A slide with one chart, a section divider, a dataset example and a comparison of two methods should look different. If several consecutive slides share the same skeleton, check whether the content really calls for it. The exception is a deliberate series: slides presenting parallel results of the same kind (e.g. three generalization tests) may share one layout on purpose, so the audience recognises them as a set and can compare them.

Useful layout patterns (choose by content, don't rotate through them mechanically):

- **Big figure + claim title**, optional one-line label on the figure.
- **Single statement**: one large sentence, lots of space (section dividers, a final take-home message). Not for a lone number.
- **Build-up**: the same diagram over several slides, with the new part highlighted each time.
- **Before/after or A vs. B**: two visuals side by side only when the comparison *is* the point.
- **Image + few fragments**: visual on one side, two or three short phrases on the other.

## Typography

- **Use standard fonts.** Default to sans-serif fonts installed almost everywhere and common in academic talks: Arial, Helvetica, Calibri; for Chinese, a common sans-serif such as Microsoft YaHei or Source Han Sans / Noto Sans CJK. Unusual fonts look out of place and are often missing on the presentation computer, which silently breaks the layout (rule 10).
- In LaTeX Beamer, use the fonts that come with the theme.
- If the user has a template, its fonts win.
- **Sizes** (16:9 slides, guidance not law): titles around 28–36 pt, body text and labels at least 18–20 pt, credit lines can be smaller (about 10–12 pt). Axis labels in figures must be readable from the back of the room. Paper figures are designed for print and their labels are often far too small once a single panel is placed on a slide. If so, crop more tightly, enlarge, or — for simple charts whose exact values are stated in the paper's text or tables — rebuild the chart natively from those values (see SKILL.md, stage 4).
- **Emphasis** with bold, not italics or underline. No all-caps text.

## Color and accessibility

- High contrast between text and background; plain backgrounds without images or gradients behind text.
- Color-blind-safe choices: avoid relying on red vs. green alone; pair color with a second cue (position, label, shape) when it carries meaning. Palettes such as Okabe–Ito are a safe default for categorical data.
- Keep the palette small: neutral text, one accent color, plus the template's colors.
- Mention to the user that captions on a practice run (e.g. live captions in a video-call tool) can reveal pacing and pronunciation issues — a suggestion from Naegle (2021) for audiences with hearing impairments.

## Working with templates

When the user provides a template (university, lab, Overleaf/Beamer theme):

- The template decides colors, fonts, logo placement and title-page design. Keep them.
- This skill still decides content and layout inside the template.
- Check the template against the principles and point out problems without overriding the user's choice, for example: default text sizes too small, busy backgrounds or large decorative headers that take space, a logo or footer repeated so heavily it counts as clutter. Suggest the smallest change that fixes it (larger font size, using a plainer layout from the same template).
- Never invent a university's branding or download logos; use only what the user provides.
