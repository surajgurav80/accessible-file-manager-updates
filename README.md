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

### The three modes

| Mode | In the file | What the phone does |
| --- | --- | --- |
| Inside File Flow, once | `show` left out, or `"once"` | Opens as a dialog the first time, then never again on that phone. A `notification` block is posted once as well |
| Inside File Flow, every start | `"show": "always"` | Opens as a dialog on every app start. No notification is posted in this mode |
| Notification only | `"notificationOnly": true` | Posts the message in the notification panel once and never opens a dialog inside File Flow, not even on the first start. Without a `notification` block it uses the announcement's own `title` and `message` for the notification, so the message is never lost |

`notificationOnly` also behaves safely on an older File Flow build that does not know the field: it
ignores it, and with `show` left out it shows the message as a one-time dialog instead. Leave `show`
out (or set `"once"`) whenever you use `notificationOnly`, so an older build never repeats it on
every start.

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
## `announcements.json`

One short message from the developer, shown inside the app and, when the file asks for it, in the
notification panel. Edit this file and every phone picks the message up on its next start. No new
APK is needed.

### Structure

```json
{
  "id": "announcements-on-2026-12",
  "title": "Announcements are now on",
  "message": "The full message. Line breaks are kept, so a longer message reads in short pieces.",
  "link": {
    "label": "Go to Telegram",
    "url": "https://t.me/Latags",
    "opens": "Telegram"
  },
  "show": "once",
  "notification": {
    "title": "Announcements are now on",
    "message": "File Flow can now send you messages like this one."
  }
}
```

| Field | Required | Meaning |
| --- | --- | --- |
| `id` | yes | Stable name for this message, up to 64 characters. It is how the phone remembers that this message was already seen or dismissed, so use a new `id` for a new message and keep the same `id` while only the wording changes |
| `title` | yes | Dialog title, up to 200 characters. Read by the screen reader as a heading, and the dialog opens with focus on it |
| `message` | yes | The full message, up to 4000 characters. Line breaks are kept, runs of blank lines are collapsed |
| `link` | no | One button under the message: `label` (200 characters), `url` (must start with `https://`) and `opens`, the app name the screen reader adds, for example "Telegram" |
| `buttons` | no | Up to three extra buttons, each `{ "label": "...", "url": "https://...", "opens": "..." }` with the same rules as `link`. Drawn in file order after `link`, between the message and OK, and each one also becomes an action button on the notification that opens its own address directly. A fourth item is ignored |
| `show` | no | `once` (the default) shows the message until it is dismissed and never again on that phone. `always` shows it on every app start until the file changes or is removed |
| `notificationOnly` | no | `true` makes the message a notification only: it is posted in the notification panel once and never opens as a dialog inside File Flow, not even on the first start. Leave it out for the normal dialog behaviour |
| `notification` | no | Also post the message in the notification panel: `title` up to 200 characters, `message` up to 500. If either is empty it falls back to the announcement's own title or message |

### Rules the app enforces

- A file with no `id`, `title` or `message` is rejected as a whole, and the phone keeps the last good
  copy it already has. A `link` without an `https://` url is dropped, the message still shows.
- `show` only accepts `once` or `always`; anything else is treated as `once`.
- The whole file may be at most 64 KB.
- Invalid JSON, a missing file or a network error changes nothing on the phone.
- No tracking, no analytics: the app only downloads this file.

### How the app uses it

- The app fetches this file quietly in the background at launch, with a 4 second timeout, and caches
  it on the phone. It never waits for the network and never blocks a screen.
- The message is shown as a dialog on the home screen only. It is never shown over the player, a
  folder, the About screen or the settings, and it is held back while audio is playing. In those
  cases it waits and appears the next time the home screen is shown.
- The dialog reads the title as a heading, then the message in full, then one button for `link` and
  for each `buttons` entry in file order, each announced with the app it opens, then an OK button. Focus starts on the title, and closing the
  dialog puts focus back on the first row of the file list.
- A message with `"notificationOnly": true` never opens a dialog. The notification is the whole
  message, and it is recorded as handled once it is posted.
- Dismissing the dialog (OK, the link button, or the Back gesture) records the `id` in the app's own
  storage on that phone. A `once` message is never shown again after that.
- Every `buttons` entry is also an action on the notification, so tapping "Join" there opens
  Telegram straight away, without opening File Flow first. Android shows at most three actions, and
  all of them once the notification is expanded; the collapsed row shows the title and the message.
  `link` is a dialog button only, so use `buttons` when the button should also be in the panel.
- When the file has a `notification` block, the notification is posted once for that `id`, never
  repeated on every start, and only if notifications are allowed. It is posted as soon as the file is
  seen, either at app start or by the background check below, so it can arrive without the app open. Tapping it opens the app. On
  Android 13 and later the app asks for notification permission once, in words, on a later start
  after the first one. The app needs that permission for its playback controls too, so the request is
  not tied to this file. A refusal is remembered and never asked again.
- Offline, the cached message is used. On a first run with no cache, there is simply no message.

### Background delivery and the notification

- The app checks this file at start, and also from a background check about every 15 minutes, so a new
  message reaches the phone without the app being opened. The check needs a network connection and is
  restored automatically after a phone restart.
- Android decides exactly when that check runs. It is normally within about 15 minutes of the
  message being published, but the phone may delay it to save battery, and it can delay it for hours
  in Doze or deep sleep. On phones with strict battery management (OPPO, vivo, Xiaomi and similar)
  it can be stopped altogether unless File Flow is allowed to run in the background.
- Settings has two rows that help: "Notifications" opens the system page where notifications can be
  allowed or blocked and the sound changed, and "Background delivery" shows whether the app is
  unrestricted and asks Android for the exemption that keeps the checks running.
- The notification uses its own channel, "File Flow messages", at high importance, with vibration and
  a short two note chime that is bundled in the app. If the phone cannot read the bundled chime, the
  phone's own default notification sound is used instead. The channel can be changed or silenced in
  Android's notification settings for File Flow.

### Editing safely

Edit the file on GitHub, keep it valid JSON (double quotes around strings, no trailing commas), keep
the url on `https://`, then commit to `main`. If something is wrong, phones keep the previous message
until it is fixed. To stop all announcements, empty the file or delete it; phones then show nothing
new.
