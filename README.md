# Study Roadmap

My notes while preparing for research in AI for cybersecurity (malware analysis, intrusion detection, vulnerability discovery). I use this repository as a prove of my progress as well, as get my findings in one place.

Site: https://gudst0nks.github.io/Study-Roadmap/

## Layout

```
content/
  index.md          home page
  reading-list.md   papers read and to read
  writeups/         one note per paper
  reproductions/    one note per reproduced experiment
```

`content/` can be opened directly as an Obsidian vault. `[[wikilinks]]`, callouts, tags and LaTeX work on the site.

## How the site is built

Every push to `main` builds the site with [Quartz](https://quartz.jzhao.xyz) through the [Quartz GitHub Action](https://github.com/quartz-community/action) and publishes it to GitHub Pages. Only notes live in this repo; Quartz is fetched at build time. Settings are in `quartz.config.yaml`.

To keep a note off the site, put it in a `private/` folder or add `draft: true` to its frontmatter.

## AI usage disclosure

This repo was set up with help of Claude AI. I use it for:
- Set up this page website structure.
- Check the validity of my statements.
- Find more related works.
- Ask open questions to check my understanding of the material.

What AI did not do:
- AI did NOT write nor edit any of the write ups. These are written in my own words and by my understanding.
- AI did NOT generate any data/statistics that I add to the repository

This repository is made to show _MY_ own thinking, not how I can use the public LLM technologies.
