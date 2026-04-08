# zshns.dev

Personal website — blog, digital garden, and project portfolio.

## Stack

- [Astro 5](https://astro.build) — static site generator
- Custom CSS — Substack-inspired editorial design
- [Spectral](https://fonts.google.com/specimen/Spectral) + [Inter](https://rsms.me/inter/) — self-hosted via Fontsource
- [Pagefind](https://pagefind.app) — static search
- [@astrojs/rss](https://docs.astro.build/en/guides/rss/) — RSS feed

## Content

Drop markdown files in the right folder:

- `src/content/blog/` — blog posts
- `src/content/garden/` — digital garden notes (seedling/growing/evergreen)
- `src/content/projects/` — project showcases

## Development

```bash
npm install
npm run dev        # localhost:4321
npm run build      # build + pagefind index
```

## License

Content: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
Code: [MIT](https://opensource.org/licenses/MIT)
