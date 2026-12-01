# Using beli from Python

```python
from beli import Beli

with Beli.from_session() as beli:          # the session saved by `beli login`
    for r in beli.rankings.list("RES", sort="score")[:10]:
        print(f"{r.score:.1f}  {r.business.name}")

    beli.export().write("beli.json")
```

## Credentials

`Beli()` takes its credentials from the first of these that has any, and never mixes them:

1. its arguments: `email` or `phone` with `password`, or `refresh_token`, or `access_token`;
2. `session_file`, if it holds a session that hasn't expired;
3. the environment: `BELI_REFRESH_TOKEN`, or `BELI_PASSWORD` with `BELI_EMAIL` or `BELI_PHONE`.

New tokens are saved to `session_file` whatever the source. Nothing touches the network until the first call, or until you call `beli.login()`.

```python
beli = Beli(email="you@example.com", password="...", session_file="~/.config/beli/session.json")
```

## Options

| Argument | Default | Meaning |
| --- | --- | --- |
| `min_interval` | `1.0` | Minimum seconds between requests |
| `max_retries` | `4` | Retries after a rate limit, a server error or a dropped connection |
| `timeout` | `30.0` | Seconds to wait for each response |
| `user_agent` | an iPhone browser's | The API refuses clients that don't look like a browser |
| `discover_hosts` | `True` | Ask Beli which servers to use before the first request |
| `http_client` | a new one | An `httpx.Client` of your own |

## Methods

| | Methods |
| --- | --- |
| `beli` | `me()`, `categories()`, `export(categories=None, on_progress=None)`, `get(path, params=None)`, `login()` |
| `beli.rankings` | `list(category, sort=None)`, `all()`, `visit_dates(business_id)`, `count()`, `count_this_year()` |
| `beli.notes` | `list()`, `get(business_id)` |
| `beli.scores` | `list()`, `averages()` |
| `beli.photos` | `list()` |
| `beli.bookmarks` | `list(category)` |
| `beli.guides` | `list()`, `items()`, `get(guide_id)` |
| `beli.users` | `get(user_id)`, `followers()`, `following()`, `streak()` |
| `beli.places` | `search(term, city=...)`, `hours(business_id)`, `trending(category)` |

Most methods take `user=` to read another user's data instead of yours. Results are [pydantic](https://docs.pydantic.dev) models from `beli.models`. Fields beli doesn't know about yet are kept in each model's `model_extra`, so a new field in Beli's API doesn't break anything.

`beli.get(path)` reads any other endpoint and returns its JSON. `{me}` in the path becomes your user id.

## asyncio

`AsyncBeli` has the same methods, awaited:

```python
from beli import AsyncBeli

async with AsyncBeli.from_session() as beli:
    rankings = await beli.rankings.list("RES")
```

It runs a `Beli` on a background thread, so the one-second pacing still applies across all calls.

## Errors

Every exception is a `BeliError`:

| Exception | When |
| --- | --- |
| `AuthenticationError` | Logging in failed, or no usable credentials are left |
| `BadRequestError` | HTTP 400, usually a missing parameter |
| `PermissionDeniedError` | HTTP 403: often a private profile |
| `NotFoundError` | HTTP 404 |
| `RateLimitError`, `ServerError` | HTTP 429 or 5xx, after every retry was used |
| `UnexpectedResponseError` | Beli answered in a form this version can't read. Its message names the endpoint and fields, never your data. Upgrade, or [open an issue](https://github.com/vmenon04/beli/issues). |

`APIError`, the parent of the HTTP errors, quotes the start of Beli's response in its message. Leave that out when you share an error.
