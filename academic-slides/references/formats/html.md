# HTML slides

- Default to a single self-contained HTML file using a slide framework such as reveal.js, so it can be opened in any browser.
- **Offline risk**: if the framework or fonts load from a CDN, the slides need internet at the venue. Tell the user, and either inline the dependencies or remind them to export a PDF (reveal.js: open with `?print-pdf` and print to PDF).
- **Fonts**: system font stacks (e.g. `Arial, Helvetica, sans-serif`; for Chinese add `"Microsoft YaHei", "PingFang SC", "Noto Sans CJK SC", sans-serif`) rather than web fonts that may fail to load.
- **Template**: if the user has brand colors or a logo, define them once as CSS variables and reuse them; don't recreate a university's branding from memory.
- **Speaker notes**: reveal.js `<aside class="notes">…</aside>` per slide; the speaker view opens with the S key.
- **Navigation**: section dividers and agenda slides as ordinary slides; a small section marker can be a fixed element updated per slide.
- **No transitions or fragment animations** beyond building up a diagram. In reveal.js, set `transition: 'none'`.
- Test that the file opens and slides fit at 16:9 without scrolling.
