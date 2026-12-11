# Which TVs and monitors have AirPlay, by brand and year

One CSV: what 12 TV makers say about AirPlay on their own pages (Samsung, LG, Sony, TCL, Hisense, Vizio, Roku, Amazon
Fire TV, Panasonic, Sharp, REGZA and Philips), plus the Samsung and LG smart monitors that have it, one row per group
of models, each row linked to the maker's own page. <!-- rows -->26<!-- /rows --> rows, read on the makers' pages on
**<!-- checked -->6 December 2026<!-- /checked -->**.

- **The table, readable:** https://screencommand.app/airplay-tvs
  (also in [German](https://screencommand.app/de/airplay-tvs), [Spanish](https://screencommand.app/es/airplay-tvs),
  [Japanese](https://screencommand.app/ja/airplay-tvs) and [Korean](https://screencommand.app/ko/airplay-tvs))
- **The file:** [`airplay-tvs.csv`](airplay-tvs.csv) (UTF-8, comma-separated, one header row), the same file as
  https://screencommand.app/airplay-tvs.csv. A workflow copies it from there once a month when it has changed.

## Columns

| Column | What it holds |
|---|---|
| `maker` | The TV or monitor maker, as it writes its name. `Amazon` is Fire TV smart TVs |
| `device` | `TV` or `smart monitor` |
| `models` | The models or series the maker's page names, in its words |
| `years` | The model years, where the maker's page gives them; otherwise `not stated on the maker’s page` |
| `airplay` | `yes, on these models` if the page lists AirPlay for them; `some models only` if the maker says only some have it; `not stated on the maker’s page` where the page doesn't say. A page's silence is never written as "no" |
| `maker_says` | What the maker's page says about AirPlay, quoted where it is short, and how to turn it on where the page says |
| `sources` | The maker's page(s) for the row, space-separated |
| `checked` | The day the row was read on the maker's pages |

## Sources

Every row comes from the maker's own website: support articles, spec pages and sheets, Help Guides, user manuals and
announcements, linked in the row's `sources`. Nothing comes from shops, reviews or forums. A model the makers' pages
don't mention isn't marked as lacking AirPlay: the file just doesn't list it. Features can differ from one country to
the next, so the rows say which country's page they come from where it matters.

Some pages couldn't be read. Apple's list of AirPlay TVs no longer shows any TVs. Sony's support articles refuse
automated reading, so Sony's row links its TVs' Help Guides, which give no years. And vizio.com sends visitors outside
the US to another site, so Vizio's row links Vizio's online user manuals, which give model numbers but no years.

Found a wrong cell? Open an issue with the maker's page that shows it.

## Licence

[CC BY 4.0](LICENSE). Use it anywhere, including in articles, wikis, apps and AI answers, as long as you credit
"ScreenCommand (screencommand.app)" and link https://screencommand.app/airplay-tvs. Brand and model names are
trademarks of their owners.

To cite it: ScreenCommand, "Which TVs and monitors have AirPlay", checked <!-- checked -->6 December 2026<!-- /checked -->,
https://screencommand.app/airplay-tvs.

## Changelog

- **2026-12-11:** First publication on GitHub. Later changes come from the site; the commit history lists each one.
- **2026-12-06:** Every row read on the makers' own pages; the page and its CSV went live on screencommand.app.

Maintained by [Simple Products](https://simpleproducts.studio), the makers of ScreenCommand.
