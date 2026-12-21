# F3 Spirit of St. Louis website

This static site uses Astro and Starlight. Edit the Markdown and MDX pages in
`src/content/docs/`. Store images used by those pages in `src/assets/` and
files served as-is in `public/`.

Use Node 22.23.4 from `.nvmrc` or a newer supported Node release.

| Command | Purpose |
| --- | --- |
| `npm ci` | Install dependencies from the committed lockfile |
| `npm run dev` | Start the local development server |
| `npm run build` | Generate the static site in `dist/` |
| `npm run preview` | Preview the generated site locally |
| `npm audit` | Check the full dependency tree for known advisories |

Cloudflare Pages reads the static response headers from `public/_headers`,
which Astro copies into `dist/`. Use `npm exec -- wrangler pages dev dist`
to verify the headers locally. Astro's own preview server serves the static
pages without applying Cloudflare's header rules.

The npm overrides under `svgo` keep its selector parser on a patched release.
Review them when upgrading Astro or SVGO.
