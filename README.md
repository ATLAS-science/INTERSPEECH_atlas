# INTERSPEECH Authors Atlas

**Open the atlas: https://atlas-science.github.io/INTERSPEECH_atlas/**

A map of the people of **INTERSPEECH, the yearly conference of the International Speech Communication Association**: the largest meeting
on speech: how people speak and hear, and how machines learn to do the same. For example: a telephone that writes down what you say,
a program that reads a book aloud in a natural voice, a hearing aid that takes the noise of a street away.

INTERSPEECH grew out of two conferences that were held in turn: **EUROSPEECH** in Europe (the first one, in 1987, was called
*European Conference on Speech Technology*) and **ICSLP** on the other continents (since 1990). Since 2000 they are one yearly
conference, and since 2004 its name is INTERSPEECH. So this is one map with all three names.

- Every circle is a person who took part in INTERSPEECH.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.
- People linked by a chain of co-authors (a co-author of a co-author, and so on) form a *group*.
  The colours show the largest groups.

Click a circle to see the person's INTERSPEECH papers and co-authors.
Type a name or a word of a title in the search box.

## What is inside

All 39 conferences from 1987 to 2026 (there was none in 1988).

- **Papers**: all papers of the proceedings with the session they were given in, for example "Speech Synthesis I".
  A paper shown on a poster is a paper here: the conference makes no difference in quality between the two.
- **Show & Tell**: the demonstrations, shown with a label of their own.
- **Keynotes, invited and survey talks, tutorials**, and the **chairs** of the sessions where a printed programme names them.
- **Workshops**: 30 workshops that were held only together with INTERSPEECH are atlases of their own, because they have their own
  organizers. The list is in [WORKSHOPS.md](WORKSHOPS.md). The workshops that were also held alone or with other conferences are in
  [Speech-Workshops_atlas](https://github.com/ATLAS-science/Speech-Workshops_atlas) (speech synthesis, speech and lips, children's speech ...) and
  [NLP-Workshops_atlas](https://github.com/ATLAS-science/NLP-Workshops_atlas) (SIGDIAL, IWSLT, SLPAT).

The exact numbers of the current build are in [`data/stats.json`](data/stats.json).

## Where the data come from

- [dblp](https://dblp.org/db/conf/interspeech/), the computer science bibliography (dump of 2026-12-28, licence CC0).
  dblp gives every author an id of their own, so two people with the same name stay two circles.
- [ISCA Archive](https://www.isca-archive.org/), the open library of the International Speech Communication Association: the sessions,
  the keynotes and the papers of the workshops. Every year of it was compared with dblp on 2027-01-01: the two agree, and the few papers
  that only the archive has were added (`data/sources/extra.tsv`).
- [Crossref](https://www.crossref.org/), the register of the numbers (DOI) of papers: the third check of the same day. Nothing is missing
  except 11 papers of 2021, 2023 and 2024 whose numbers are registered but which the archive does not hold.
- The printed programmes of INTERSPEECH: the chairs of the sessions, tutorials, talks, workshops and their organizers.

## What is missing

- The chairs of the sessions of 1987-2000, 2003-2005, 2007, 2009-2015 and 2020-2022.
- The keynotes of 2000.
- The tutorials of 1987-2001, 2004, 2009, 2015 and most of 2012 and 2014.
- The organizers of many workshops before 2015, and the papers of the workshops that printed no book in the ISCA Archive.

Do you know something that is missing or wrong? Press "Suggestions & corrections" on the page, or open an
[issue](https://github.com/ATLAS-science/INTERSPEECH_atlas/issues).

## Files

| File | What it is |
|---|---|
| `docs/` | the web page and its data |
| `data/programs/interspeech<year>.txt` | the papers of one conference, one line each, with the sessions of the programme |
| `data/workshops.yaml` | the list of conferences: number, dates, place |
| `data/sources/parts.tsv` | which works belong to INTERSPEECH, their kind and section |
| `data/sources/extra.tsv` | the works dblp lacks |
| `data/sources/talks.tsv`, `chairs.tsv` | keynotes, talks, tutorials, panels; session chairs |
| `data/sources/workshop-*.tsv`, `hosts.tsv`, `editions.tsv` | the workshops: what was given there, when and where |
| `<workshop>/data/`, `docs/<workshop>/` | the data and the page of one workshop |
| `tools/import_workshops.py`, `tools/build_workshops.sh` | write and build the workshops |
| `tools/import_dblp.py` | writes the programme files |
| `tools/build_atlas.py`, `tools/check_atlas.py` | build and check the atlas (the same in all [conference atlases](CONFERENCE-ATLAS.md)) |

To rebuild: `pip install -r requirements.txt`, then `python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
