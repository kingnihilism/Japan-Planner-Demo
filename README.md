# Japan Travel Planner · Fictional Demo

A standalone portfolio copy of the V13 planner. The November 2031 itinerary, accommodations, prices, providers, and saved places are fictional examples, not reservations or travel advice. The download has no personal planner backup or Git history.

## Open the demo

Unzip this folder and open `index.html` in a desktop browser. For consistent browser storage, serve the folder locally instead:

```sh
python3 -m http.server 8080 --bind 127.0.0.1
```

Then open http://127.0.0.1:8080. Try Today in Japan, change a lodging estimate in Logistics, or schedule a fictional saved place. The trip dates start in November 2031, so Today in Japan opens in preview mode.

## Keep it separate

- Demo browser storage has its own keys, including its theme and Travel Ops. Do not replace your personal planner with these files.
- Import only backups exported by this demo. The demo uses a separate backup version and marker and rejects personal planner backups. Never commit or publish an exported backup containing your own entries.
- To publish, use a clean destination with no personal planner history. This download does not update or remove any previously published files, pages, commits, or cached copies.

## Publish on GitHub Pages

In this repository, open **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/(root)**, and save. After deployment finishes, the demo URL is https://kingnihilism.github.io/Japan-Planner-Demo/.

This repository contains fictional sample data only. Never upload your personal planner exports here. Making a source repository private is separate from controlling an already published website; review the original planner's Pages settings before using it for private information.
