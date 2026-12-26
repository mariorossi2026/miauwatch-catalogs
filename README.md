# Miauwatch catalogs

A source catalog for Miauwatch: one list of indexers, Stremio addons and Nuvio repositories to
choose from. To use it, add this address as a **Source catalog**:

```
https://raw.githubusercontent.com/mariorossi2026/miauwatch-catalogs/main/sources.json
```

Adding the catalog only lists its sources; you choose which ones to add. Only add sources you have
permission to use where you live. The sources belong to their own authors, and nothing here
contains any media.

## Contents

- `sources.json`: the catalog.
- `definitions/`: extra indexer definitions, in the
  [Cardigann YAML format](https://wiki.servarr.com/en/prowlarr/cardigann-yml-definition), that are
  missing from the Prowlarr and Jackett collections or don't search by IMDb id there.

| Definition | What it adds |
| --- | --- |
| `animetosho.yml` | Anime from AnimeTosho's JSON feed, by AniDB episode, AniDB anime or text |
| `eztv-api.yml` | TV episodes by IMDb id |
| `therarbg.yml` | Movies and TV by title, season packs included |
| `therarbg-imdb.yml` | The newest releases of one title by IMDb id |
| `torrentio.yml` | One title or episode by IMDb id |

`animetosho.yml` uses two Miauwatch extensions of the format: an `anime-search` mode, and a
`release` field that marks a curated pick.

## License

[MIT](LICENSE)
