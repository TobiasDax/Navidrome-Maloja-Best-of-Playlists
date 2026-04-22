# Navidrome Best-of Playlist Creator

Creates **"04 - Best of - YEAR"** playlists in [Navidrome](https://www.navidrome.org/) from [Maloja](https://github.com/krateng/maloja) scrobble data.

For each year, it fetches the top 50 most-played tracks from Maloja, matches them against your Navidrome library, and creates or updates the corresponding playlist. Tracks not found in the library are written to a `missing_tracks_YYYYMMDD.md` report.

## Features

- Fetches top 50 tracks per year from Maloja
- Fuzzy title + artist matching (handles slight name differences)
- Deduplicates by track identity — won't add two versions of the same song
- Idempotent: re-running updates existing playlists with newly added tracks
- Missing tracks report in Markdown

## Requirements

- Python 3.8+ (stdlib only, no dependencies)
- A running [Maloja](https://github.com/krateng/maloja) instance
- A running [Navidrome](https://www.navidrome.org/) instance

## Setup

Copy `.env.example` to `.env` and fill in your details:

```bash
cp .env.example .env
```

```env
MALOJA_URL=http://your-maloja:42010
NAVIDROME_URL=http://your-navidrome:4533
NAVIDROME_USER=your_username
NAVIDROME_PASS=your_password

# Optional: restrict which years to process
# BESTOF_YEARS=2020,2021,2022
```

## Usage

```bash
python create_bestof_playlists.py
```

If no `.env` file is present, the script prompts interactively for all values.

After the run, check `missing_tracks_YYYYMMDD.md` for tracks that weren't found in your library.

## Playlist naming

Playlists are named `04 - Best of - YEAR` (e.g. `04 - Best of - 2022`). The `04` prefix groups them together in Navidrome's playlist view alongside other recap playlists.
