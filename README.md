# Queensland: law in git

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is the law of Queensland, Australia, which global-law lists at `australia/queensland/acts/` (code `AU-QLD`).

The text is in English, exactly as the source prints it.

## What this repository holds

- 115,444 text files in 981 folders (87.8 MB); `corpus.json` records 981 acts.
- Version held: the current text only.

## Source

- Publisher: Office of the Queensland Parliamentary Counsel, State of Queensland.
- Address read: https://www.legislation.qld.gov.au
- Checks made before reading and the legal basis: [SOURCES.md](SOURCES.md).

## Dates

- The history is a snapshot: its first commit, "as collected 2026-12-13", is dated at noon UTC on that day. There is no commit per change of the law.
- The date of each act is in its file, in the front matter key `date`.
- The commit date is the day the collection was closed, not a date of any act.

## Files

- Top level: `LICENSE`, `act/`, `corpus.json`, `sl/`.
- Example of a text file: `act/1830/009/long-title.md`.
- Each act is a folder, with one file per article, section or schedule and a `README.md` that carries the heading of the act.
- Each text file starts with front matter (between `---` lines) that gives at least the title, the date and the official address of the act; the text follows as the source prints it.
- `corpus.json` describes the collection (publisher, language, number of acts, version held).

## How it is checked

- 0 of 115,444 text files start with front matter; 0 carry all of `title`, `date`, `kind`, `official_url`, `level`, `jurisdiction`, `unit`, `language`, `status`.
- `corpus.json` records 981 acts; the folder holds 115,444 text files in 981 folders (an act here is a folder of several files).
- The checks are mechanical: counts and the presence of keys. The wording of each act was not compared with the source a second time.

## What "author" means

The author and committer of the commits are the identity of this collection, not a legislator and not the publisher. Who made each act is stated in the act itself.

## Licence and reuse

- Visibility decided for this repository: **public**.
- Basis: licence: CC BY 4.0.
- Reason: the publisher licenses Queensland legislation under Creative Commons Attribution 4.0.
- The statement in full, with the words of the statute or of the publisher: [LICENSE](LICENSE).

## Limits

This is not an official publication. The binding text is the one published by Office of the Queensland Parliamentary Counsel, State of Queensland. Only the acts in this folder are included; notes on coverage are in `corpus.json`.
