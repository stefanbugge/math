# CLAUDE.md

- `index.html` is generated. After adding, renaming or removing a file in
  `lessons/`, run `python3 scripts/build_index.py` and commit the result. Never
  edit `index.html` by hand.
- Lessons are standalone HTML files in German (`lang="de"`). The link text on
  the index comes from each lesson's `<title>`.
- Lesson filenames start with a two-digit number (`01-`, `02-`, …) giving the
  order Stefan's daughter works through them. A new lesson gets the next number
  unless Stefan says where it goes; use `git mv` when renumbering.
