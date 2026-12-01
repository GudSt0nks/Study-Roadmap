# Study Roadmap

My notes while preparing for research in AI for cybersecurity (malware analysis, intrusion detection, vulnerability discovery).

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
