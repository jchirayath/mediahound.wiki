# MediaHound Wiki

**MediaHound** turns photos of your DVD / VHS / Blu-ray and CD / vinyl covers into a sleek,
searchable, self-hosted catalog — offline-first and open-source.

- 📖 Project overview & install: see the [README](https://github.com/jchirayath/mediahound#readme)
- 🏗️ Architecture: [ARCHITECTURE.md](https://github.com/jchirayath/mediahound/blob/main/ARCHITECTURE.md)

## Guides

- **[[Editing and Persisting Changes]]** — fix titles and make them stick (admin server vs. export);
  why edits sometimes "revert on rebuild" and how to prevent it.
- **[[Command Reference]]** — `init`, `build`, `serve`, `import`, `export`.

## Quick start

```bash
pip install mediahound          # or: pipx install mediahound
mediahound init mysite
# add cover photos under mysite/RawImages/video (movies) and /audio (music)
cd mysite && mediahound build
mediahound serve --admin        # preview + edit; edits save straight to data/
```
