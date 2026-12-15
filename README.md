# Farming Bench website

The public website for Farming Bench (the benchmark repository is still named
`farmer-bench`), built as a standalone Jekyll site in `farmingbench.github.io`.

The site documents the system: a farming benchmark and game that was built
with SubQ Savant. It deliberately describes how the system was built rather
than how this website was made.

## Stack

- Jekyll 4 for pages, layouts and data
- Tailwind CSS 4 for utilities and the design tokens
- daisyUI 5 (with the `farmbench` custom theme) for components
- `@tailwindcss/typography` for long-form copy
- No runtime JavaScript framework

## Run it locally

Ruby 3.x, Bundler and Node 22+ are required.

```sh
npm install
npm run css:build
bundle install
bundle exec jekyll serve
```

Then open <http://127.0.0.1:4000>.

Or run the CSS watcher and Jekyll together:

```sh
npm run dev
```

To build without serving:

```sh
npm run css:build
bundle exec jekyll build
```

The output lands in `_site/`.

> Note: run Jekyll from this directory. `_tailwind/`, `_includes/` and
> `_layouts/` are ignored as content because of their leading underscores.

## CSS pipeline

- Source: `_tailwind/input.css`.
- Output: `assets/css/style.css`, committed so Jekyll can build even without
  the Node toolchain.
- `@import "tailwindcss" source(none)` disables Tailwind's automatic source
  detection; explicit `@source` rules point it at the Jekyll HTML, Markdown,
  includes and layouts (and never at its own output).
- The `farmbench` daisyUI theme maps the paper/ink/wheat/green identity into
  daisyUI theme tokens.

Rebuild the CSS after changing templates, blog posts or theme tokens:

```sh
npm run css:build
```

## Structure

```
farmingbench.github.io/
├── _config.yml            Site metadata, SEO defaults and theme
├── _data/navigation.yml   Primary navigation
├── _data/tools.json       Generated tool catalog for the Tool Explorer
├── _includes/             head (SEO), header, footer
├── _layouts/              default and post layouts
├── _tailwind/input.css    Tailwind + daisyUI source
├── assets/
│   ├── css/style.css      Generated CSS (committed)
│   └── img/               circle logo, hero banner, favicons, OG card
├── index.html             Home
├── ai-mode.html           /ai/
├── game-mode.html         /game/
├── benchmark.html         /benchmark/
├── tools.html             /tools/ (Tool Explorer, data from _data/tools.json)
├── leaderboard.html       /leaderboard/
├── catalog.html           /catalog/
├── blog.html              /blog/
├── blog/                  Field notes (Markdown)
├── faq.html               /faq/
├── sitemap.xml            Generated sitemap
├── robots.txt
├── 404.html
├── package.json
└── .github/workflows/pages.yml
```

Pages are HTML with YAML front matter, except blog posts, which are Markdown so
kramdown renders their formatting. `permalink` sets the public URL, and `nav`
marks the active navigation item.

## SEO

- `_includes/head.html` emits the title, description, canonical URL, Open Graph
  and Twitter tags, and JSON-LD (`WebSite` for pages, `BlogPosting` for posts).
- `sitemap.xml` and `robots.txt` are Liquid templates over the site pages.
- Set `url` in `_config.yml` when the domain is final. Canonical links, absolute
  OG image URLs and the sitemap all use it; leave it empty and those tags are
  omitted rather than emitted relative.
- The social card is `assets/img/og-card.png` (1200x630).

## Content notes

- The site describes both modes of the project: AI mode (the agent benchmark)
  and game mode (human play in the local dashboard).
- The marketing name is **Farming Bench**, even though the repository and
  internal ids still say `farmbench` / `farmer-bench`.
- No benchmark results are published yet. The leaderboard page is an explicit
  empty state; do not add model rankings until a season has passed the validity
  gates. Results are provisional until the project reaches gold.
- One year is the minimum benchmark horizon. Multi-year runs are possible and
  carry consequences forward; do not describe the benchmark as capped at one
  year.
- Do not publish tick counts. Describe the year in days, phases and seasons.
- Each model gets one run per season. Do not reintroduce median-of-N or a
  minimum number of ranked attempts: a run is at least twelve months, so five
  runs would be sixty months of simulation, and a farmer asks for help once.
- Session length is a per-run setting: one simulated day is one agent session
  by default, and a run may declare 7, 30, 90 or 365 days per session. It is
  recorded with the season and the leaderboard can be filtered by it. Always
  say "by default"; never claim every day is a separate session.
- The only run instructions on the site are the dev dashboard:
  `bun install --frozen-lockfile` then `bun run dev`, which serves both the
  Elysia API and the Astro client at <http://127.0.0.1:4310>. Do not add CLI
  play or serve commands.
- Do not publish per-phase round budgets; they are subject to change. Describe
  the interactive phases and the crew/work-order limit instead.
- Keep scoring language plain: what the farm is worth running, and what it
  would fetch if sold. Avoid dual-basis jargon and exploit/calibration detail.
- The project is MIT licensed. The open-source risk note (training on the code,
  models simulating a year ahead) lives on the methodology page and the FAQ.
- `_data/tools.json` is generated from the main repository's tool registry
  (`src/farmbench/tools/registry.ts`) and powers the Tool Explorer. Every count,
  domain, phase and argument key on `/tools/` comes from that file; regenerate
  it when the registry changes.
- Follow [@FarmingBench](https://x.com/FarmingBench) for links to the project.
- Facts come from the main repository's `README.md` and `lat.md/` knowledge
  graph. Quote figures conservatively and keep the "partial benchmark" caveat.

## Deploy

`.github/workflows/pages.yml` builds the CSS, then Jekyll, then deploys to
GitHub Pages. Set the Pages source to "GitHub Actions" in the repository.
