# reels

Parikalp Instagram media. Files are public so Instagram can fetch them.
Nothing is posted until Aarsh approves each asset after watching it.

## Folders

| Folder | What goes here |
|---|---|
| `1-need-changes/` | Rendered, but something must change before it can go out. The reason is in its script file. |
| `2-ready/` | Finished and waiting for Aarsh's yes. |
| `3-uploaded/` | Live on Instagram. `3-uploaded/stories/` holds posted stories. |
| `scripts/` | One script per reel plus [`CATALOG.md`](scripts/CATALOG.md), the list of every reel made. Check it first so the same reel isn't made twice. |
| `profile/` | Profile picture and the link-in-bio page. |

## File names

`YYYY-MM-DD_<ID>_<short-slug>.mp4`, with the cover next to it as `..._cover.jpg`.
The date is the day the reel was made, so each folder stays sorted by date.

## Adding a reel

1. Read `scripts/CATALOG.md`. Don't repeat an angle or a main fact.
2. Put the video (and cover) in `2-ready/` or `1-need-changes/`.
3. Add `scripts/<ID>.md` with the voiceover, caption and notes, and add a row to the catalog.
4. Once it's posted, `git mv` it to `3-uploaded/` and update its status and Instagram link in the script and catalog.

## Links for Instagram

Use jsDelivr pinned to a commit (it serves `video/mp4`; raw GitHub links don't):
`https://cdn.jsdelivr.net/gh/aarsh-jain-iitg/reels@<commit>/2-ready/<file>.mp4`
Old links pinned to earlier commits keep working after files move.
