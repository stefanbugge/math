# math

Interactive math lessons, one self-contained HTML file each in `lessons/`,
served with GitHub Pages.

## Adding a lesson

1. Drop the `.html` file into `lessons/`, named with the next number in
   front, e.g. `04-Zahlenstrahl.html`. The number sets the order on the start
   page (shown as "Lektion 4"). To put a lesson between two existing ones,
   rename the later files up by one. Its `<title>` becomes the link text; an
   optional `<meta name="description" content="…">` shows as a subtitle.
2. Regenerate the start page:

   ```bash
   python3 scripts/build_index.py
   ```

3. Commit and push. The deploy workflow also re-runs the script before
   publishing, so the live index stays complete even if step 2 is skipped.
