# MOTUS Release Radar

Tracks the deployed version of **[motus.dot.gov](https://motus.dot.gov)** — FMCSA's USDOT
Registration System — over time, so there's a public, timestamped record of *when* FMCSA ships
new versions and *what changed*.

A scheduled job checks the site **hourly** and appends a new entry **only when a version changes**,
so every row below is a real deploy. Liveness of the checker is visible in the
[Actions](../../actions) tab.

## What's tracked

| Field | Where it comes from | Notes |
|---|---|---|
| **Build** | site footer | Frontend build timestamp (only on the page, not the API) |
| **Web Version** | site footer | Frontend bundle version (only on the page, not the API) |
| **Server Version** | site footer + API | Backend version |
| **Seeder Version** | site footer + API | Data seeder version |
| **DB Migration Version** | site footer + API | Migration timestamp (`migrationTimestamp`) |
| **Migration #** | API only | Numeric `migrationVersion` — not shown in the footer |

The footer is JavaScript-rendered, so capture uses a headless browser (Playwright). The same run
also reads the public, unauthenticated endpoint `GET /api/auth/version` for the numeric migration
number and `nodeEnv`.

## Files

- [`data/versions.ndjson`](data/versions.ndjson) — append-on-change log; one JSON record per deploy.
- [`data/latest.json`](data/latest.json) — current values + last-checked timestamp + status. Stable
  file for downstream consumers (e.g. motusbugs.com) to read.
- [`data/errors.ndjson`](data/errors.ndjson) — capture failures (site unreachable / footer missing).

## Run it yourself

```sh
bun install
bunx playwright install chromium
bun run check
```

Run the isolated capture regression tests with `bun test` after installing Chromium.
The tests use a local fixture server and temporary data directories, so they do not
contact MOTUS or modify the tracked version history.

## Version history

<!-- CHANGELOG:START -->
| Detected (UTC) | Build | Web | Server | Seeder | DB Migration | Migration # |
|---|---|---|---|---|---|---|
| 2026-12-28T20:28:12.097Z | Dec 23, 2026, 7:02:28 PM EST | 1.1.39 | 1.2.67 | 100 | 2026-12-22T1312 | 429 |
| 2026-12-24T02:03:14.193Z | Dec 22, 2026, 10:38:58 PM EST | 1.1.39 | 1.2.67 | 100 | 2026-11-03T1010 | 428 |
| 2026-12-17T15:29:56.290Z | Dec 15, 2026, 1:35:00 PM EST | 1.1.38 | 1.2.66 | 100 | 2026-11-03T1010 | 428 |
| 2026-12-15T05:53:56.342Z | Dec 11, 2026, 3:59:05 PM EST | 1.1.38 | 1.2.66 | 100 | 2026-11-03T1010 | 428 |
| 2026-12-11T04:10:53.269Z | Dec 9, 2026, 2:27:34 PM EST | 1.1.38 | 1.2.66 | 100 | 2026-11-03T1010 | 428 |
| 2026-12-04T06:55:19.462Z | Dec 2, 2026, 12:00:29 PM EST | 1.1.38 | 1.2.66 | 100 | 2026-11-03T1010 | 428 |
| 2026-12-02T06:20:46.217Z | Nov 30, 2026, 2:55:22 PM EST | 1.1.38 | 1.2.66 | 100 | 2026-11-03T1010 | 428 |
| 2026-11-25T23:53:53.438Z | Nov 25, 2026, 10:18:09 AM EST | 1.1.38 | 1.2.66 | 100 | 2026-11-03T1010 | 428 |
| 2026-11-20T01:31:47.087Z | Nov 19, 2026, 2:14:54 PM EST | 1.1.38 | 1.2.66 | 100 | 2026-11-03T1010 | 428 |
| 2026-11-11T02:24:05.031Z | Nov 10, 2026, 11:00:54 AM EST | 1.1.38 | 1.2.66 | 100 | 2026-07-27T1200 | 423 |
| 2026-11-06T16:29:23.222Z | Nov 2, 2026, 1:06:32 PM EST | 1.1.38 | 1.2.66 | 100 | 2026-07-27T1200 | 423 |
| 2026-10-27T23:21:16.982Z | Oct 26, 2026, 12:58:24 PM EDT | 1.1.38 | 1.2.66 | 100 | 2026-07-27T1200 | 423 |
| 2026-10-23T06:45:03.461Z | Oct 22, 2026, 4:17:51 PM EDT | 1.1.38 | 1.2.66 | 100 | 2026-07-27T1200 | 423 |
| 2026-10-22T19:52:03.824Z | Oct 21, 2026, 11:41:10 AM EDT | 1.1.38 | 1.2.66 | 100 | 2026-07-27T1200 | 423 |
| 2026-10-20T00:54:37.703Z | Oct 19, 2026, 3:31:24 PM EDT | 1.1.38 | 1.2.66 | 100 | 2026-07-27T1200 | 423 |
| 2026-10-15T23:25:55.050Z | Oct 15, 2026, 12:11:23 PM EDT | 1.1.38 | 1.2.66 | 100 | 2026-07-27T1200 | 423 |
| 2026-10-13T19:39:26.862Z | Oct 9, 2026, 3:01:28 PM EDT | 1.1.38 | 1.2.66 | 100 | 2026-07-27T1200 | 423 |
| 2026-10-08T00:34:58.682Z | Oct 6, 2026, 1:26:04 PM EDT | 1.1.37 | 1.2.65 | 100 | 2026-07-27T1200 | 423 |
| 2026-10-06T03:52:46.428Z | Oct 5, 2026, 11:11:29 AM EDT | 1.1.37 | 1.2.65 | 100 | 2026-07-27T1200 | 423 |
| 2026-10-02T00:20:54.163Z | Sep 28, 2026, 11:16:46 AM EDT | 1.1.37 | 1.2.65 | 100 | 2026-07-27T1200 | 423 |
| 2026-09-25T05:36:56.483Z | Sep 24, 2026, 12:28:37 PM EDT | 1.1.37 | 1.2.65 | 100 | 2026-07-27T1200 | 423 |
| 2026-09-18T02:13:02.956Z | Sep 16, 2026, 5:54:57 PM EDT | 1.1.37 | 1.2.65 | 100 | 2026-07-27T1200 | 423 |
| 2026-09-15T02:29:37.417Z | Sep 11, 2026, 9:16:58 AM EDT | 1.1.37 | 1.2.65 | 100 | 2026-07-27T1200 | 423 |
| 2026-09-03T23:41:49.839Z | Aug 25, 2026, 10:52:56 AM EDT | 1.1.37 | 1.2.65 | 100 | 2026-07-27T1200 | 423 |
| 2026-09-03T21:30:58.809Z | Sep 1, 2026, 11:16:17 AM EDT | 1.1.37 | 1.2.65 | 100 | 2026-07-27T1200 | 423 |
| 2026-08-29T02:36:59.038Z | Aug 25, 2026, 10:52:56 AM EDT | 1.1.37 | 1.2.65 | 100 | 2026-07-27T1200 | 423 |
| 2026-08-20T21:18:49.075Z | Aug 18, 2026, 11:08:48 AM EDT | 1.1.37 | 1.2.65 | 100 | 2026-07-27T1200 | 423 |
| 2026-08-17T23:13:41.169Z | Aug 17, 2026, 5:01:12 PM EDT | 1.1.37 | 1.2.65 | 100 | 2026-07-27T1200 | 423 |
| 2026-08-06T23:49:58.719Z | Aug 6, 2026, 10:55:33 AM EDT | 1.1.36 | 1.2.63 | 100 | 2026-07-27T1200 | 423 |
| 2026-08-05T20:57:35.023Z | Aug 5, 2026, 2:04:45 PM EDT | 1.1.36 | 1.2.63 | 100 | 2026-07-27T1200 | 423 |
| 2026-07-31T21:57:42.188Z | Jul 30, 2026, 5:54:19 PM EDT | 1.1.36 | 1.2.63 | 100 | 2026-07-27T1200 | 423 |
| 2026-07-23T21:57:01.394Z | Jul 23, 2026, 2:13:32 PM EDT | 1.1.36 | 1.2.62 | 98 | 2026-07-22T1200 | 419 |
| 2026-07-21T22:46:00.672Z | Jul 21, 2026, 11:11:49 AM EDT | 1.1.36 | 1.2.62 | 98 | 2026-07-13T0716 | 417 |
| 2026-07-20T17:26:26.760Z | Jul 20, 2026, 12:15:16 PM EDT | 1.1.36 | 1.2.60 | 97 | 2026-07-13T0716 | 417 |
| 2026-07-16T22:51:56.942Z | Jul 16, 2026, 3:17:41 PM EDT | 1.1.36 | 1.2.60 | 97 | 2026-07-13T0716 | 417 |
| 2026-07-14T21:47:48.024Z | Jul 14, 2026, 12:14:12 PM EDT | 1.1.36 | 1.2.59 | 97 | 2026-07-13T0716 | 417 |
| 2026-07-09T22:13:57.869Z | Jul 9, 2026, 10:26:39 AM EDT | 1.1.36 | 1.2.59 | 97 | 2026-07-01T1200 | 415 |
| 2026-07-07T23:48:01.493Z | Jul 7, 2026, 11:06:52 AM EDT | 1.1.36 | 1.2.59 | 97 | 2026-07-01T1200 | 415 |
| 2026-07-02T23:10:08.859Z | Jul 2, 2026, 11:20:17 AM EDT | 1.1.36 | 1.2.57 | 97 | 2026-07-01T1200 | 415 |
| 2026-06-30T23:58:56.976Z | Jun 30, 2026, 11:00:30 AM EDT | 1.1.36 | 1.2.57 | 97 | 2026-06-12T1127 | 414 |
| 2026-06-28T18:05:41.646Z | Jun 26, 2026, 5:11:44 PM EDT | 1.1.36 | 1.2.55 | 97 | 2026-06-12T1127 | 414 |
| 2026-06-26T18:23:08.047Z | Jun 26, 2026, 1:23:53 PM EDT | 1.1.36 | 1.2.55 | 97 | 2026-06-12T1127 | 414 |
| 2026-06-26T02:29:31.683Z | Jun 25, 2026, 4:09:10 PM EDT | 1.1.35 | 1.2.54 | 97 | 2026-06-12T1127 | 414 |
| 2026-06-24T02:15:36.030Z | Jun 23, 2026, 7:14:10 PM EDT | 1.1.35 | 1.2.54 | 97 | 2026-06-12T1127 | 414 |
| 2026-06-20T05:03:53.893Z | Jun 19, 2026, 7:02:51 PM EDT | 1.1.35 | 1.2.54 | 97 | 2026-06-12T1127 | 414 |
| 2026-06-18T23:42:57.710Z | Jun 18, 2026, 4:42:28 PM EDT | 1.1.35 | 1.2.54 | 97 | 2026-06-12T1127 | 414 |
| 2026-06-17T06:01:37.745Z | Jun 16, 2026, 12:33:22 PM EDT | 1.1.35 | 1.2.52 | 97 | 2026-06-12T1127 | 414 |
| 2026-06-13T02:31:02.593Z | Jun 12, 2026, 7:37:28 PM EDT | 1.1.35 | 1.2.52 | 97 | 2026-06-12T1127 | 414 |
| 2026-06-12T02:38:02.082Z | Jun 11, 2026, 5:34:33 PM EDT | 1.1.35 | 1.2.51 | 97 | 2026-06-08T1200 | 413 |
| 2026-06-11T05:22:04.089Z | Jun 10, 2026, 6:07:01 PM EDT | 1.1.35 | 1.2.50 | 97 | 2026-06-08T1200 | 413 |
| 2026-06-10T22:48:22.377Z | Jun 10, 2026, 12:48:45 PM EDT | 1.1.35 | 1.2.50 | 97 | 2026-06-08T1200 | 413 |
| 2026-06-09T02:50:13.993Z | Jun 8, 2026, 7:09:38 PM EDT | 1.1.35 | 1.2.50 | 97 | 2026-06-08T1200 | 413 |
| 2026-06-08T09:18:31.971Z | Jun 7, 2026, 9:27:58 PM EDT | 1.1.35 | 1.2.50 | 97 | 2026-06-06T1500 | 412 |
| 2026-06-07T05:17:00.809Z | Jun 6, 2026, 7:57:57 PM EDT | 1.1.35 | 1.2.49 | 97 | 2026-06-06T1500 | 412 |
| 2026-06-06T06:47:29.204Z | Jun 5, 2026, 10:54:07 PM EDT | 1.1.35 | 1.2.48 | 97 | 2026-06-05T1430 | 409 |
| 2026-06-05T06:59:10.329Z | Jun 4, 2026, 7:18:34 PM EDT | 1.1.35 | 1.2.47 | 97 | 2026-06-03T1200 | 408 |
| 2026-06-04T19:29:59.579Z | Jun 3, 2026, 10:47:42 PM EDT | 1.1.35 | 1.2.47 | 97 | 2026-06-03T1200 | 408 |
<!-- CHANGELOG:END -->
