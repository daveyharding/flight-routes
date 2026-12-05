# Flight route table

This is the flight route table that the SkyPixel app downloads about once a month, so its routes stay current between app updates.

- `manifest.json` gives the table's source date, file name, size in bytes, SHA-256 checksum, and route and airline counts. The app checks all of these before it uses a download.
- `routes-<date>.tsv.gz` is a gzipped, tab-separated table with one line per callsign: ICAO airline, flight number, then the ICAO airport codes joined by `-`. For example: `BAW	123	EGLL-OTHH`.

The data comes from [Virtual Radar Server standing data](https://github.com/vradarserver/standing-data), released under CC0 1.0 (see `LICENSE`). Routes that name an airport missing from the app's airport list are left out.

The table is rebuilt on the 1st of each month by `tools/build-routes.mjs --bundle` in the app's repository. Each rebuild is opened here as a pull request, and merging it publishes the new table through GitHub Pages.

The route data is crowd-sourced and filed per callsign, so it can be out of date. It's for information and entertainment only, not for navigation or safety use.
