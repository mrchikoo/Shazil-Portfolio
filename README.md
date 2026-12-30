# Shazil Katchhi - Portfolio

Personal portfolio of **Shazil Katchhi**: AI/ML engineer in Berlin and M.Sc. Artificial Intelligence student at BTU Cottbus-Senftenberg. Agentic AI, RAG and LLM evaluation, plus computer vision and edge ML.

Live site: <https://shazil-katchhi.vercel.app/>

A static site: plain HTML/CSS/JS, no build step, no framework. The only external dependency is Google Fonts.

**Languages:** German is the default. A DE/EN switch in the top bar swaps the whole page and remembers the choice in the browser. Quotes in the References section stay in their English original.

## What's on the page

[`index.html`](index.html) is a single dark, neon-styled scrolling page:

- **Hero**: name, one-line pitch, availability (working student, Berlin, 15-20 h/week), portrait, skills ticker
- **About**: summary, education, languages
- **Experience**: Echocene (AI Engineering Intern), Acaira (AI/ML Developer), SkMotiv (Software Engineering & IoT Intern)
- **Projects**: 15 projects with filters (LLM and RAG, ML and vision, Systems). Each tile expands for details and has a GitHub link
- **Skills**: LLMs and agents, RAG and evaluation, engineering
- **References** and **Contact** (email, LinkedIn, GitHub, CV download)

Highlights: `rag-eval-harness`, a German ticket-triage LoRA fine-tune, a German tutor agent, `jobex` (job-posting extractor), an IEEE-published sign-language-to-speech system and more. All repositories: <https://github.com/mrchikoo>.

## Files

| File | Description |
|---|---|
| [`index.html`](index.html) | Main portfolio (the dark neon page above). Self-contained: styles and script are inline. |
| [`design-a.html`](design-a.html), [`design-b.html`](design-b.html) | Alternate designs of the same content: A (editorial, sticky side rail) and B (dark, LLM-trace theme). Marked `noindex`. |
| [`device.html`](device.html) | Earlier handheld-device ("SK-01") edition with keyboard navigation. |
| [`vision.html`](vision.html) | Earlier clean scrolling layout. |
| [`archive/`](archive/index.html) | Older designs kept for reference (editorial, N64, macOS, PS5, Switch, XMB). |
| [`assets/`](assets) | Photos: `profile-3.jpg` is the portrait on the main page, `profile.jpg` is used by the older pages. |
| [`Lebenslauf_Shazil_Katchhi_DE.pdf`](Lebenslauf_Shazil_Katchhi_DE.pdf), [`Lebenslauf_Shazil_Katchhi_EN.pdf`](Lebenslauf_Shazil_Katchhi_EN.pdf) | CV in German and English. The download buttons serve the one that matches the page language. `Shazil_Katchhi_CV.pdf` is a copy of the German CV kept so old links keep working. |
| `robots.txt`, `sitemap.xml` | Search engine files. |

## Editing

The pages are plain static HTML, so edit them directly. In `index.html`:

- **Projects**: each project is a `<div class="pr" data-c="llm|ml|sys">` block. Copy one, change the text and links. `data-c` decides which filter chip shows it.
- **Colours**: the neon palette is the `--n1`, `--n2`, `--n3` variables at the top of the `<style>` block.
- **Experience**: the `.job` articles in the `#experience` section.

**Two languages:** `index.html` holds the German page inside `<div id="app">` and the English page inside `<template id="tpl-en">`. Change text in both. Layout and CSS are shared.

When changing the layout, check it at phone width (about 375 px) as well as desktop.

## Run locally

```bash
git clone https://github.com/mrchikoo/Shazil-Portfolio.git
cd Shazil-Portfolio
python3 -m http.server 8000
# open http://localhost:8000
```

Opening `index.html` directly in a browser also works.

## Deploy

Any static host works. The live site is on Vercel; on GitHub Pages use Settings > Pages > deploy from the `main` branch, root folder.

## Contact

[GitHub](https://github.com/mrchikoo) · [LinkedIn](https://www.linkedin.com/in/shazil-katchhi-7336a6252/) · [Email](mailto:skkatchhi61@gmail.com)

(c) Shazil Katchhi. Portfolio content and photos are not licensed for reuse. The iPhone OS emulation project credits Kelindi's [2007.mobile](https://2007.mobile/).
