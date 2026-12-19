# Updating the companion

There is no build step and no software to install. The whole programme lives
inside `index.html`. You edit that one file on GitHub and commit.

## Changing a talk

1. Open `index.html` in your repository on github.com and click the pencil
   (**Edit this file**).
2. The programme is near the top, in a block that starts
   `<script type="application/json" id="meeting">`. A long comment just above
   it explains the format. Everything below the programme is the app itself —
   leave it alone.
3. Find the talk and change it:

   ```json
   { "time": "09:45 - 10:10", "title": "Swadhin Chandra Jana",
     "desc": "Centriole assembly" },
   ```

   Change the time, swap the speaker, rewrite the title. To remove a talk,
   delete its whole `{ … }` block including the comma. To add one, paste a new
   block where it belongs — the order here is the order on screen.
4. **Commit changes.**

That is the entire procedure. Within a minute or so, anyone who opens the
companion with a signal sees the new version. People without a signal keep the
copy they already have, which is what you want in a lecture hall.

## Three rules

1. **Keep the punctuation.** Every line is `"name": "value",` with a comma —
   except the last one inside a `{ }` or `[ ]`, which has none.
2. **Times need both ends:** `"09:45 - 10:10"`, not `"09:45"`. An item with
   only a start time still appears, but will not go into anyone's calendar.
3. **Never paste in smart quotes.** If you draft the text in Word or Google
   Docs it will turn `"` into `"` and the page will not read it. Type
   directly into GitHub's editor, or paste through a plain-text editor first.

## If you make a mistake

The page does not go blank. It shows a red line at the top naming the line
number in `index.html`, and carries on showing the last version that worked,
so delegates are never stranded. Fix the line, commit, and the red line goes
away.

## Other changes

| What | Where |
| --- | --- |
| A notice at the top of the programme (room change, cancelled talk) | `"notices": [ { "when": "Day 2", "text": "…" } ]` — set it back to `[]` when it is stale |
| Session names and chairs | the `{ "type": "session", … }` blocks |
| Wifi, meals, posters, who to call | the `"help"` and `"contacts"` sections |
| The line under the countdown before the meeting | `"before_line"` |
| Meeting name, dates, venue | the `"meeting"` section at the very top |
| Colours | the `"theme"` section |

## Things that are not in this file

- **The app's name on a phone home screen** is in `manifest.webmanifest`.
  Only worth touching if the meeting is renamed.
- **The icon** is `icon-192.png`, `icon-512.png` and `apple-touch-icon.png`.
  Replace them with your own square images to use the institute's logo.
- **`sw.js`** makes it work offline. Leave it alone.

## Worth knowing

- The link is unlisted, not private. Anyone who has it can open it, so do not
  put anything in here that would matter if it circulated.
- Starring a talk does not set a phone reminder by itself — no web page can do
  that. The **Add to calendar** button on the Schedule tab is what gives people
  a real 10-minute alert, which is why it is there.
- It must be served over https for the offline part to work. GitHub Pages is
  fine. Opening the file from a hard disk is not.
- Times are read as Indian Standard Time.
