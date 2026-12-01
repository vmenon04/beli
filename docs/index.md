---
description: An unofficial, read-only Python client and exporter for Beli, the restaurant ranking app.
---

# How beli works

beli is an unofficial, read-only Python client for [Beli](https://beliapp.com), the restaurant ranking app. Beli has no public API and no export button, so your rankings, notes and photos live only in the app. beli reads them through the same private API the app uses and writes them to files you keep: JSON, CSV or SQLite.

The rest of the documentation covers [getting started](../README.md), [the `beli` command](cli.md), [the export files](export.md) and [using it from Python](python.md).

> Not affiliated with or endorsed by Beli. The API is reverse engineered and can change without notice. Use it on your own account.

## What it can read

Your ranked places with their scores and rank, the dates you visited, your written notes, photos, the Want to Try list, your guides and the places in them, and your score averages. It can also look up other users' public lists, search for places and read opening hours.

## How it talks to Beli

- **The app's own API.** The Beli app is a web view, and its API is the one beli calls. The endpoints were documented by two earlier projects, [horse-3903/beli-api-spec](https://github.com/horse-3903/beli-api-spec) and [ProjectBarks/beli-api](https://github.com/ProjectBarks/beli-api). Like the app, beli first asks Beli which servers to use and falls back to built-in ones if that fails.
- **Read-only by construction.** The only requests that aren't reads are logging in and refreshing the session. Anything else is refused inside the client before it is sent, and a test makes sure that stays true.
- **Polite.** Requests are spaced one second apart. When Beli asks it to slow down, or a server error comes back, beli waits (as long as Beli says, or longer each time) and tries again, up to four times.
- **Honest about change.** When Beli changes its API, a response no longer fits what beli expects. Instead of returning wrong data, beli raises an error naming the endpoint and the fields that changed, without quoting your data.

## Your login

`beli login` exchanges your email (or phone) and password for a session, and saves only the session, never the password. A session lasts about a week between uses, and beli refreshes it as it goes. If you sign in to Beli with Apple or Google, there is no password to give: you capture a refresh token from the app's traffic instead (see [the `beli` command](cli.md#logging-in)).

## Versions

beli is on PyPI as [`beli-client`](https://pypi.org/project/beli-client/) and imports as `beli`. Until 1.0, a minor release (0.2 to 0.3) may include breaking changes, and a patch release doesn't. Each release's changes are in the [changelog](../CHANGELOG.md).

The code is open source under the MIT licence: [github.com/vmenon04/beli](https://github.com/vmenon04/beli).
