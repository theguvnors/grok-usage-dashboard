# Grok Usage Dashboard

Open-source interactive dashboard to visualize Grok bot usage across agents. Self-contained HTML for easy sharing and reuse by colleagues.

## Live preview

Open [the live dashboard](https://theguvnors.github.io/grok-usage-dashboard/) or view the raw file.

## What's inside

- Summary cards for top consumers
- Interactive bar chart (Chart.js)
- Detailed table of bots and their activity status
- Instructions for adapting the data

## How to use / reuse

1. Fork this repo.
2. Edit the data in `index.html` (the Chart.js dataset and the table rows) with your own Grok bot usage numbers.
3. GitHub Actions deploys the site from `master`. If Pages is not enabled yet, the first workflow run configures it; alternatively, set repo Settings → Pages → Source to GitHub Actions.
4. Share the resulting URL or the HTML file with colleagues.

This is a static snapshot based on one user's analysis. For a living version, wire a Grok Bot to regenerate the HTML on a schedule and commit it back.

## License

MIT — feel free to adapt and share.
