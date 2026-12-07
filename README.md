# bpm-lookup

A personal tool for cleaning up a large, long-lived music library. It matches tracks by artist and title against online music databases and fills in missing metadata, starting with tempo (BPM).

## What it does

- Reads an exported Apple Music library (`Library.xml`)
- Looks up each track's BPM by artist and title
- Produces a review list of proposed changes; nothing is written to the library until each batch is approved

## Data sources

BPM data provided by [GetSongBPM.com](https://getsongbpm.com)

Additional metadata may come from [MusicBrainz](https://musicbrainz.org) and [AcousticBrainz](https://acousticbrainz.org).

## Setup

1. Copy `.env.example` to `.env`
2. Put your GetSongBPM API key in `.env`

`.env` and all library exports are ignored by git, so keys and personal library data never get committed.
