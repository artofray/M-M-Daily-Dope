<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# Run and deploy your AI Studio app

This contains everything you need to run your app locally.

View your app in AI Studio: https://ai.studio/apps/drive/1low508IJVxSkcXPRRM9qkZcztytVMPVw

## Run Locally

**Prerequisites:**  Node.js


1. Install dependencies:
   `npm install`
2. Set the `GEMINI_API_KEY` in [.env.local](.env.local) to your Gemini API key
3. Run the app:
   `npm run dev`

## The Daily Dope

`index.html` is the newspaper. It reads one file, `public/edition.json`, and shows it.

1. Copy `edition.example.json` to `public/edition.json` and write the day's stories.
2. Put character pictures in `public/cast/`, named like `gale.webp`. Both stay out of git.
3. Run `npm run dev`.

Rules for every edition:
- Real stories need a source link and a `check`: `official` (compared with the official source), `opened` (full article read) or `summary` (search summary only).
- Only `wire` and `fringe.ours` are made up. The page labels both.
- No invented quotes from real people, and no jokes in `straight`.

The earlier music community page is now `community.html`.
