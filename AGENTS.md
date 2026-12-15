# AGENTS.md

Guidance for AI coding assistants working on the BYU Cybersecurity Student Association (BYU CSA)
website. The people asking you for changes are club officers, and many of them are not web
developers. Keep changes small, explain what you changed in plain words, and point them to the file
they could edit themselves next time.

`README.md` is the full officer guide. Read the section that matches the request before you make
the change, and follow it rather than inventing a new way.

## The project

- An [Astro](https://astro.build) static site, published to GitHub Pages at https://byu-csa.github.io
  by `.github/workflows/deploy.yml`.
- Repo: `BYU-CSA/byu-csa.github.io`. The default branch is `master`. It is a fork, so `gh pr create`
  needs `-R BYU-CSA/byu-csa.github.io --base master`.
- Node 22 or newer (`.nvmrc`). Astro is the only dependency.

## Where changes go

Most requests are content changes. Make them in content or config, not in page templates.

| Request | Edit |
| --- | --- |
| Add or change an event | a new file in `src/content/events/`, copied from `_TEMPLATE.md`, named `YYYY-MM-DD-short-name.md` |
| Blog post | a new file in `src/content/blog/`, copied from `_TEMPLATE.md` |
| Officer added, changed or removed | `src/content/officers/` (one file per officer, see below) |
| FAQ on the Join page | `src/content/pages/faq.md` (each question starts with `### `) |
| Meeting times and rooms, email, social links, mission, header menu, home page cards | `src/config.ts` |
| Colors | `src/styles/theme.css` |
| Logo, favicon, link preview image | `public/` |

Only touch `src/pages/`, `src/components/` or `src/layouts/` when the request is about layout or
design and can't be done in the files above.

### Content rules

- Frontmatter fields must match the schemas in `src/content.config.ts`. Start from the folder's
  `_TEMPLATE.md`.
- Dates are `YYYY-MM-DD`. Put text values in double quotes, especially if they contain a colon.
- Files starting with `_` are ignored. `draft: true` hides an event or post without deleting it.
- Officers:
  - `team` picks the heading the officer appears under. Teams and their order are
    `OFFICER_TEAMS` in `src/config.ts`.
  - An officer with no `team` is in the presidency, which is shown first with large cards and bios.
    The other teams get compact cards that show the name and role only.
  - `order` sorts officers within a team, lowest first.
  - Don't add an officer's email, photo or other personal details unless the request says that
    officer wants them public.

## Things that are deliberate (don't "fix" them)

- **Checkups page is hidden.** `SITE.showCheckups` in `src/config.ts` is `false`. The content in
  `src/content/pages/checkups.md` is kept on purpose. Only change the switch when asked.
- **Discord events.** `src/lib/discordEvents.ts` adds events from the club Discord server's Events
  tab at build time, using the `DISCORD_BOT_TOKEN` GitHub secret.
  - It skips recurring events on purpose. The weekly meetings already appear on the home page from
    `SITE.meetings`.
  - Events from partner clubs (for example WiCyS) that are posted on the same Discord are meant to
    show.
  - With no token, the loader skips quietly. That is expected when you build on your own computer.
- **No JavaScript, trackers, analytics, cookies, web fonts or third-party scripts.**
  - Every page sends a Content Security Policy that blocks scripts. It is set in
    `src/layouts/BaseLayout.astro`.
  - Don't add a script, embed or external resource, and don't loosen the policy, unless the officer
    asks for it explicitly. If they do, follow "Adding a script or embed" in `README.md`.
- **One dependency.** Don't add npm packages. If a request seems to need one, say so and ask first.

## Secrets

Never put a token, password or API key in any file, commit, PR description or chat message. The
Discord bot token lives only in the repo's GitHub secret `DISCORD_BOT_TOKEN`. If someone pastes a
secret, tell them to reset it in the service it came from (for the bot, the Discord Developer Portal)
and to save the new one only as a GitHub secret.

## Checking your work

```bash
npm install
npm run build
```

The build must finish with no errors.
- The warning that the `blog` or `events` collection is empty is fine.
- To look at the result, run `npm run dev` and open http://localhost:4321.
- For a layout change, check it both at desktop width and at phone width.

## Git workflow

- Work on a new branch and open a pull request into `master`. Never push to `master` directly: a
  push to `master` publishes the site.
- Commit and push only when the officer asks you to.
- Keep each PR to one change. Give it a plain-English title that describes the change, for example
  "Add Feb 4 web security workshop".
