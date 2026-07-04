# Notion Content Widget Starter Pack

This pack contains a self-contained HTML widget for your content tracking page.

## What it includes
- Weekly reel output tracker
- Fear meter / action meter
- Creator streak
- Reel pipeline numbers
- 30-day consistency heatmap
- Random mission generator
- Hook vault using browser localStorage

## How to edit
Open `content-command-center.html` in a code editor.

Find this section:

```js
const CONFIG = {
  weeklyTarget: 7,
  postedThisWeek: 3,
  fearMeter: 72,
  creatorStreak: 5,
  ...
}
```

Change the values according to your content tracking page.

## How to use inside Notion
1. Host the HTML file publicly using GitHub Pages, Netlify, Vercel, Cloudflare Pages, or your own domain.
2. Copy the hosted URL.
3. In Notion, type `/embed`.
4. Paste the hosted URL.
5. Resize the embed block.

## Important
This version does not connect to your Notion database automatically.
For automatic live data, build a small backend/API layer so your Notion API token is not exposed in client-side JavaScript.
