# golfduel-play

Public GitHub Pages landing for Golf Duel challenge links.

Live site: https://warblingduke.github.io/golfduel-play/

How the game is built, with a Grok Bot studio: [BUILDING.md](BUILDING.md).

Preferred share format (HTTP 200, so iMessage previews show the challenged course):

`https://warblingduke.github.io/golfduel-play/p/<slug>/?c=CODE&course=<slug>&mode=MODE&score=N&from=NAME&par=N`

Example: `https://warblingduke.github.io/golfduel-play/p/bethpage-black/?c=BP-7QK2&course=bethpage-black&mode=3holes&score=27&from=Maya&par=11`

The older query form on the site root still works, but its iMessage preview uses the generic card:

`https://warblingduke.github.io/golfduel-play/?c=CODE&course=slug&mode=MODE&score=N&from=NAME&par=N`

The path form `/c/CODE?...` is also supported. GitHub Pages serves that from `404.html` with an HTTP 404 status; the page still renders for people who open it.

Regenerate the per-course pages after adding `img/<slug>.jpg` and `og-<slug>.png`:

`python3 tools/gen_course_pages.py`

The Open in Golf Duel button uses the `golfduel://c/CODE?...` custom scheme. Get the beta points at the TestFlight link.

No analytics, no third-party scripts, no secrets.
