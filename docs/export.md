# The export files

```bash
beli export                     # beli-export.json
beli export -f csv              # beli-export.csv and beli-export-want-to-try.csv
beli export -f sqlite           # beli-export.db
beli export -c RES,BAR -o ~/beli.csv -f csv
```

An export reads your rankings and notes, which must succeed, and then your photos, Want to Try list, guides and score averages. If one of those optional parts fails, the export still finishes and prints a warning saying which part is missing.

Each ranked place gets a **rank** within its category, from the highest score down. Places with equal scores keep the order Beli gave them.

## JSON

One file with everything, including the raw records Beli sent, so nothing is lost:

| Key | Contents |
| --- | --- |
| `schema` | `beli-export/1` |
| `exported_at`, `generator` | When, and with which version of beli |
| `user` | Your profile |
| `rated` | One row per ranked place (columns below) |
| `want_to_try` | One row per place on your Want to Try list |
| `guides` | Your guides, each with the ids of its places |
| `averages` | Your score averages |
| `raw` | Beli's own records for rankings, notes, photos and bookmarks |
| `warnings` | Parts that couldn't be read |

## CSV

Two files, for spreadsheets: `<name>.csv` with your ranked places and `<name>-want-to-try.csv`. Lists such as visit dates or cuisines are joined with `; `.

Columns of the ranked places: `rank`, `category`, `score`, `name`, `business_id`, `neighborhood`, `city`, `country`, `cuisines`, `price`, `lat`, `lng`, `note`, `visit_dates`, `latest_visit`, `ranked_at`, `photos`, `guides`, `website`, `google_place_id`, `beli_link`, `ranking_id`.

The Want to Try file has the place's details plus `category` and `added_at`.

## SQLite

A database to query, with one table per kind of record:

| Table | Rows |
| --- | --- |
| `places` | Every place you ranked or saved: name, neighborhood, city, country, cuisines, price, location, website, phone, Google place id, Beli link |
| `rankings` | Your ranking of a place: category, rank, score, when ranked, latest visit |
| `visits` | One row per visit date |
| `notes` | Your written note for a place, and when you wrote it |
| `photos` | Your photos: image and thumbnail URLs, description, when taken |
| `want_to_try` | Places on your Want to Try list, by category, and when added |
| `guides`, `guide_places` | Your guides and the places in each |
| `meta` | The schema version, export time, username and user id |

The `rated` view joins them into one list:

```bash
sqlite3 beli-export.db "SELECT rank, score, name, city, note FROM rated WHERE category = 'RES' LIMIT 10"
```

Photos are exported as links to Beli's servers, not downloaded.
