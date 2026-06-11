# Adding media

Four ways to get titles into your catalog. All of them work in the admin console under
`mediahound app` / `serve --admin` / the desktop app.

## ➕ Drag-and-drop photos (easiest)

Click **➕ Add photos**, choose 🎬 Movies or 🎵 Music, and drag your cover pics in (or pick files).
Each photo is validated, saved into the right folder, and catalogued automatically. No file copying.

## 📱 From your phone (QR)

```bash
mediahound app --phone
```

A **QR code** prints in the terminal. Scan it with your phone on the **same Wi-Fi**, tap
**➕ Add photos → Take Photo**, and the covers upload straight into your catalog.

- Uploads are **token-protected** — only the phone that scanned the code can add photos.
- Nothing leaves your network. Use it on a trusted Wi-Fi only.
- API-key and Publish actions stay disabled in phone mode (localhost-only).

## ⬆ Import a CSV (no photos needed)

Click **⬆ Import list** (or `mediahound import yourlist.csv`). Only a `title` column is required;
extra columns (year, artist, format, …) fill in what they can, and `--online` enriches each row.
See [`examples/sample-import.csv`](https://github.com/jchirayath/mediahound/blob/main/examples/sample-import.csv).

## 📁 The RawImages folders (CLI)

When you scaffold with `mediahound init`, photos go here and are routed by media type:

```
RawImages/
  video/   → movies (DVD, VHS, Blu-ray, LaserDisc)
  audio/   → music  (CD, vinyl, cassette)
```

Photos left directly in `RawImages/` are treated as movies. Then run `mediahound build`
(add `--online` to fetch cover art & metadata). Builds are **incremental** — only new photos
(tracked by sha256) are processed.

## What happens to an added photo

It's identified (OCR / vision), enriched (movies: TMDB / OMDb / Wikidata + JustWatch; music:
MusicBrainz + Cover Art Archive), and added to the catalog. Couldn't identify it? It lands in the
**Unidentified** queue where you can name it by hand. See **[[Editing and Persisting Changes]]**.
