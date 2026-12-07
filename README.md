# Odds or Even - the record

Our EuroLeague picks, published before each game and never changed afterwards.

* `data/euroleague/<season>/R<round>/calls/<time>.json` - one file per publish, holding only the games it added.
  A file is never edited once it is here.
* `<file>.ots` - an OpenTimestamps proof that the file existed at that time (anchored in Bitcoin a few hours
  after publishing; check it at https://opentimestamps.org or with `ots verify`).
* `data/ledger.csv` - every published file with its SHA-256 fingerprint. The same fingerprint is posted on X
  (@OddsorEven) when the file goes out.
* `round.json` - the round's published picks together, for the site.

A pick is the side we take, at the line and odds shown when it was published (handicap from the pick's own side,
or over/under on a total). On a whole-number line a push is void. Each game also lists the team news at the time.

For information and entertainment, 18+.
