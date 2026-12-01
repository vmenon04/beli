# The beli command

Installing `beli-client` adds a `beli` command.

```bash
beli login
beli whoami
beli rankings -c RES -n 20
beli export -f sqlite
beli get /api/score-average/{me}/ALL/
beli logout
```

## Logging in

```bash
beli login                         # asks for your email and password
beli login --phone +15555550123    # log in with a phone number instead
beli login --token <refresh token> # Apple or Google sign-in
```

The password is used once and never stored. The session goes to `~/.config/beli/session.json` (or `$XDG_CONFIG_HOME/beli/session.json`), readable only by you, and lasts about a week between uses. `beli logout` deletes it.

`BELI_EMAIL`, `BELI_PHONE` and `BELI_PASSWORD` in the environment fill in the prompts, which helps in scripts.

**Signing in with Apple or Google.** Beli then has no password for your account, so `beli login` can't ask for one. Capture the refresh token the app sends when it refreshes its session (with a proxy such as mitmproxy on your phone), and give it to `beli login --token`. A refresh token lasts about seven days.

## Commands

| Command | What it does |
| --- | --- |
| `beli whoami` | Your username, name, number of places ranked and user id |
| `beli rankings [-c CODE] [-n N] [--json]` | Your ranked list, best first. `-c` picks the category (default `RES`), `-n` limits it, `--json` prints the full records. |
| `beli export [-f FORMAT] [-o PATH] [-c CODES]` | Everything on your account, to a file. See [the export files](export.md). |
| `beli get PATH [-p KEY=VALUE ...]` | Any read endpoint, printed as JSON. `{me}` in the path becomes your user id. |
| `beli logout` | Delete the saved session |

Category codes include `RES` (restaurants), `BAR` (bars), `DES` (dessert), `BAK` (bakeries) and `COF` (coffee and tea). Your account's own list is what `beli export` uses when you don't pass `-c`.

## Options for every command

| Option | Default | Meaning |
| --- | --- | --- |
| `--session PATH` | `~/.config/beli/session.json` | Where the session is kept. `BELI_SESSION_FILE` sets it too. |
| `--interval SECONDS` | `1.0` | Minimum time between requests |
| `--version` | | Print the version |

## Exit codes

`0` on success, `1` for an error from Beli or the client, `2` when logging in failed or no usable session is left, and `130` when interrupted.
