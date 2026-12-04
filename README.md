# Niche Research Tool by Aasim — Chrome Extension

YouTube niche research that runs in **your own Chrome**, using your already
logged-in YouTube session. **No YouTube API, no API keys, no server, no
passwords.** The extension opens YouTube search and channel pages in
background tabs, reads them, applies the Hassan Ali niche criteria, and
closes the tabs again.

## Install (free, no Web Store needed)

1. Download this folder (or the ZIP of this repository) and unzip it.
2. Open Chrome → `chrome://extensions`.
3. Turn **Developer mode** ON (top right).
4. Click **Load unpacked** and select this `extension` folder.
5. The icon appears in the toolbar. Click it, paste keywords, press Start.

## How it works

1. Paste 50–100 keywords, pick language (English / German ★ HIGH RPM /
   Japanese ★ HIGH RPM), target niches (1/2/3/5), Pool and Max subscribers.
2. Press **Start**. For each keyword, the extension:
   - Opens a YouTube search with the manual-method filters (videos,
     uploaded this week, 4–20 min, your language/region).
   - Takes the channels from the fresh results and opens each channel's
     videos page and about page in background tabs (closed after reading).
   - Collects subs, total videos, channel age, and per-video views +
     upload dates for the last 30 days.
   - Applies every criterion and shows PASS/FAIL with reasons.
3. Passed niches are auto-saved (History) with main channel + competitors,
   and can be exported as CSV.
4. Research auto-stops at the target. If Chrome closes mid-run, reopening
   the popup resumes from the saved keyword.

## Criteria (Hassan Ali course, reconciled rule)

- Faceless channels only (see limitation below).
- Subs: ideal under 10K; hard ceiling — any channel above 20K = FAIL.
- Age: at least 2 channels under 3 months old.
- Views: at least 3 channels EACH at 1 lac+ (100,000) STRICT last-30-day
  views per month — per channel, not niche total.
- Competition: 3–10 channels on the same angle; top channel under 40% of
  niche monthly views (share on last-30-day views).
- Pool: under 500 total videos (under 100 ideal; over 1,000 = FAIL).
- STRICT counting: only videos clearly within the last 30 days count.
  "1 month ago" is excluded (it spans ~30–60 days).
- Death-claim / sensational titles are never counted: videos whose titles
  claim someone died are excluded from view counts and logged for manual
  checking.

## Honest limitations

- **Slow by design.** Each keyword opens ~11 pages with 3–5 second gaps so
  YouTube does not throttle it — roughly 1–2 minutes per keyword, so 50
  keywords take about 1–2 hours. Keep Chrome open + internet on.
- **Faceless is manual.** YouTube pages give no reliable faceless signal.
  Every result says "Faceless: open the channel links to confirm" — open
  the passed channels and check with your own eyes before starting.
- **YouTube layout changes can break parsing.** The extension reads
  YouTube's page data (`ytInitialData`). If YouTube changes its layout,
  results may come back empty until the parser is updated.
- **Needs a logged-in YouTube session.** It uses your Chrome login; it never
  asks for a password and never sends your data anywhere. If YouTube shows a
  sign-in/verification wall, the run pauses — finish the check in the
  browser and press Resume.
- **Death-claim filter is conservative.** Any video title claiming a death
  is excluded from view counts, including legitimate memorial listicles.
  Flagged titles are shown in the log so you can judge them yourself.
- **First page only.** Search results and each channel's video list are read
  from the first loaded page (~20–30 items). A channel posting more than 30
  videos in 30 days gets a "lower bound" note on its views.

## Files

- `manifest.json` — Manifest V3 (tabs, storage, scripting; youtube.com only)
- `popup.html` / `popup.js` — the popup UI
- `background.js` — the research engine (service worker)
- `extractor.js` — reads data from inside a YouTube tab
- `shared.js` — criteria, verdict + view/date parsers (also unit-tested)
- `icons/` — extension icons (16/48/128)
- `test/verify.js` — Node tests (run: `node test/verify.js`)
