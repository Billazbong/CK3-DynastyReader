# Dynasty Chronicle

**Dynasty Chronicle** is a companion tool for *Crusader Kings III* that allows players to explore, analyze, and preserve the history of their campaigns.

By importing a save file, the application extracts campaign data to reconstruct the history of a dynasty, including family trees, characters, titles, successions, and significant events.

## Try the app

Test the live app on [Cloudflare Pages](https://ck3-dynastyreader.pages.dev). Choose **Preview sample** to explore the character profiles, family tree, and dynasty browser with fictional data, without providing a save file.

## Planned Features

- **Family Tree** — Explore generations, marriages, descendants, and family branches.
- **Historical Timeline** — Browse significant events throughout a campaign.
- **Title History** — Track the evolution of titles and territorial possessions.
- **Character Profiles** — Explore character backgrounds, relationships, and life events.
- **Dynasty Statistics** — Analyze the growth, influence, and legacy of a dynasty.

## Project Goals

Turn *Crusader Kings III* save files into interactive historical archives, allowing players to revisit and explore their campaigns beyond the information provided by the game's interface.

## Project Status

**In planning — Initial React development environment started.**

The project scope and core features are being defined. The React application is available locally through Vite:

```bash
npm install
npm run dev
```

## Hosting and privacy

The app can be deployed as a static Cloudflare Pages site:

```bash
npm run build
npm run deploy
```

There is no application backend and no save-file upload endpoint. Saves are stored in IndexedDB inside the current browser and remain on that device. Cloudflare hosts the static JavaScript, CSS, and trait icons only.
The preview uses bundled fictional sample data and does not add anything to the local save library.

## Agent documentation

Repository-wide agent instructions are maintained in [AGENTS.md](AGENTS.md).
Feature-specific requirements are kept in small documents under [docs/features/](docs/features/).
The observed Crusader Kings III gamestate format is documented under [docs/gamestate/](docs/gamestate/).

---

*Dynasty Chronicle is an independent fan-made project and is not affiliated with or endorsed by Paradox Interactive.*