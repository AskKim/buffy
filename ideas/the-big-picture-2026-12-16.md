# The big picture — what sits around the Pedigree app

Kim's brainstorming, 2026-12-16. This is thinking about things outside and beside the current work. It is theory. Nothing here is a task to build, and no chat should be sent to build it. It rests on the Pedigree app launching first.

## The domain, as a whole

One domain with a root landing page (`/`) that introduces The Free Pedigree Project to everybody and points to the parts.

On and around it:

- **The Pedigree app.** The main product, at its own route (or subdomain).
- **A leaner version of the app.** Possible one day; Kim says this is up for debate, not decided.
- **A market platform.** A place where rabbits for sale are listed, but it does not hold the entries itself: it links out to each seller's own sale page. This is part of why an HTML for the seller and an HTML for saleable rabbits exist (or will).
- **A pedigree sharing tool for New Zealand Red breeders.** Likely on some angle of the domain. Kim calls it a slightly different kind of tool from anything else the project builds.
- **A personal blog for Kim.** A separate personal and rabbitry publication on the domain (see the Google Doc "Potential Blog Use Case And Tech Stack Reference").
- **The NZR Shared Pedigree Registry.** A static, client-side registry for New Zealand Red breeders (mentioned in the Google Doc "Domain And Site Hosting Strategy Reference").

## Where each part likely lives

Kim's read (2026-12-16): the market side and her blog side will probably have to be on Cloudflare Pages, because GitHub Pages is not meant for commercial content (hobby sales sit badly in its terms). The hosting Google Doc below already puts the blog on Cloudflare; the market page has the same reason.

## The two Google Docs behind this

Both dated 2026-11-29, in Kim's Google Drive. They are siblings, not replacements:

- **Potential Blog Use Case And Tech Stack Reference** sets the needs for the blog: static delivery, no live backend, client-side search (Pagefind), photos resized at build, video on YouTube, a visual editor writing Markdown, and an exploratory stack (Hugo leading, Eleventy or Astro as alternatives).
- **Domain And Site Hosting Strategy Reference** picks the where for three initiatives (the Pedigree app, the NZR Shared Pedigree Registry, the blog): $0 with no card, no live database, what each host allows on non-commercial and hobby-sale content, Cloudflare edge in front, GitHub Pages scoped to the open-source Pedigree project only.

## Small demo sites from the starter

Kim will likely spin up a couple of small PWA sites with `AskKim/offline-pwa-starter` to show more use cases for the engine. They are mostly demos, and they make a good first place for a new agent to get its wings.

## Order of things

None of this launches without the Pedigree app. The app comes first; this is the horizon behind it.
