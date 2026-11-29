# MatchMastersZone — asset & apply pack

Generated in-session for `@matchmastersZone` (YouTube `UC0jMjgd52Dnnw30EBuAE67g`).

| path | what it is |
|---|---|
| `APPLY-PACK.md` | record/export spec, the seven-day plan, CTA comments, change log |
| `captions/puzzle-01-en.srt` | English caption track for Puzzle Short #1 (6 cues, 0.20 s → 22.90 s) |
| `captions/puzzle-01-fa.srt` | Persian caption track for the same cut, identical timings |

## Caption tracks already live on the channel
Ep.2 `FhjzzgOjFXg` → `en` / English and `fa` / Persian, both `serving`.
Source files (read-only, unmodified): Drive `1X7bVnF-mWrmaBpNPWwULB2NqBql_BtxV`, `14FhG1p7QsjBOzVPOH6dETPkA5kL__3Cb`.

## Publishing chain used for Ep.2
`GOOGLEDRIVE_DOWNLOAD_FILE` → key → `YOUTUBE_MULTIPART_UPLOAD_VIDEO` (private) → poll to `processed` →
`YOUTUBE_UPLOAD_CAPTION_TRACK` ×2 → `YOUTUBE_ADD_VIDEO_TO_PLAYLIST` ×2 → `YOUTUBE_UPDATE_VIDEO` (public).

## To publish the same way for anything new
This tooling only accepts files that already exist in Google Drive: the upload actions need a storage key that
a Drive download produces, and chat attachments never reach it. So: record → export 1080x1920/30 fps →
put the MP4 in Drive → share the link or file ID → the chain above runs end to end.
