# File Flow data files

This repository holds the data files the File Flow app (package `com.sarsande`) reads at runtime.
Nothing here is an app build; the app downloads these files.

## `update-sarsande.json`

The update feed. The app compares its own versionCode with the `versionCode` here and offers an
update when this one is higher. `apkUrl` points at a tag-pinned release asset and `sha256` is
checked after download before the file is used. Leave `update.json` alone: it belongs to an older
version line.

## `about.json`

The text of the app's About screen. Edit this file and every phone shows the new text on its next
launch. No new APK is needed.

### Structure

```json
{
  "version": 1,
  "sections": [ { ... }, { ... } ]
}
```

- `version`: number, keep it at 1.
- `sections`: 1 to 20 sections, drawn top to bottom in this order.

Each section may contain any of these, drawn in this order:

| Field | Type | Drawn as |
| --- | --- | --- |
| `heading` | string | A section heading, announced as a heading by the screen reader |
| `lines` | array of strings | Bold single lines, for example a name |
| `paragraphs` | array of strings | Plain paragraphs, one focus stop each |
| `points` | array of `{ "label": "...", "text": "..." }` | A bulleted list, read as "label: text", one focus stop per point, position announced ("list item 3 of 8") |
| `buttons` | array of `{ "label": "...", "url": "...", "opens": "..." }` | A button that opens the url. `opens` is what the screen reader adds, for example "Telegram" or "YouTube" |

### Rules the app enforces

- A `url` must start with `https://`. A button without one is skipped.
- Invalid JSON, or a file with no usable sections, is ignored: the phone keeps the copy it already has.
- Text limits: heading and label 200 characters, a line 2000, a paragraph or point text 4000.
- At most 20 sections, 40 points and 10 buttons per section.
- Line breaks inside a string become spaces, and extra spaces are collapsed.

### How the app uses it

- The About screen opens instantly from the copy cached on the phone.
- The app fetches this file quietly in the background at launch and again when About opens, with a
  4 second timeout. It never waits for the network and never shows a spinner.
- When the fetched file differs from the copy on screen, the page redraws and says
  "About information updated."
- Offline, the cached copy is used. On a first run with no cache, the copy built into the app is used.
  The page is never empty.

### Editing safely

Edit the file on GitHub, keep it valid JSON (commas between items, double quotes around strings),
keep every url on `https://`, then commit to `main`. If something is wrong, phones simply keep the
previous text until it is fixed.

### Example

```json
{
  "version": 1,
  "sections": [
    {
      "heading": "About File Flow",
      "points": [
        { "label": "What it is", "text": "a file manager built for blind and low vision users." }
      ]
    },
    {
      "heading": "About the developer",
      "lines": [ "Developer: Lata Sarsande" ],
      "points": [
        { "label": "Teaching", "text": "I teach computer skills with a screen reader." }
      ]
    },
    {
      "heading": "Suggestions and bugs",
      "paragraphs": [ "For suggestions or to report a bug, contact on Telegram." ],
      "buttons": [
        { "label": "Contact on Telegram", "url": "https://t.me/Latags", "opens": "Telegram" }
      ]
    }
  ]
}
```
