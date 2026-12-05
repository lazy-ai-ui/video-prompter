# Video Prompter for Telegram iOS

Type a script in the chat, hold **Send**, pick **Video Prompter**, and record a round video message while the script
scrolls in the Dynamic Island, right under the front camera. Lines you have already read are pulled up into the island, so
your eyes stay on the lens and you never lose your place.

**Demo video:** [`demo.mp4`](demo.mp4) (20 s).

| Send menu | Script in the island | A line pulled in | Paused |
|---|---|---|---|
| ![Send menu with Video Prompter](screenshots/01-send-menu.png) | ![The script in the island while recording](screenshots/02-island-script.png) | ![A read line being pulled into the island](screenshots/03-line-pulled-in.png) | ![Paused: the text dims](screenshots/04-paused.png) |

This is an unofficial change to the open-source [Telegram-iOS](https://github.com/TelegramMessenger/Telegram-iOS) client. It is not
affiliated with Telegram.

## What it does

### 1. Hold Send

Type the script in the message field as usual. Hold **Send**: next to *Send Without Sound* and *Schedule Message* there is
a new item, **Video Prompter**. It shows only when a round video can be sent in this chat.

### 2. Video Prompter

A round video recording starts at once, already locked, so no finger stays on the button. The script leaves the message
field and the keyboard goes away.

### 3. The script in the Dynamic Island

The island grows into a black surface under the camera: wider first, then taller, with a slight bounce. The script fades
in and starts scrolling. The round camera preview moves down below it; every other recording control stays exactly where
it is in an ordinary recording.

### 4. Read lines are pulled into the island

When a line passes the top of the reading area, its letters peel off from the middle outwards and fly up into the island,
darkening as they go. With Reduce Motion on, they simply fade.

### 5. Tap to pause, change the speed

- **Tap the text** to pause or resume. The text dims while paused.
- **Drag** to scroll the script by hand.
- **`1×` / `1.5×`** sets the reading speed.
- **`×`** closes the prompter; the recording continues.
- Pausing the recording itself returns the surface into the island; resuming brings it back at the same line.

### 6. Send or cancel

**Send** sends an ordinary round video message, and the surface returns into the island. **Cancel** puts the script back
in the message field, so nothing is lost.

## How it works

- **`ChatTeleprompterIslandNode`** (new) is the black surface. Its collapsed frame is the island frame that
  `DeviceMetrics` reports, so it overlays the cutout exactly. It holds the open/close springs, the line layout, the
  display-link scroll (28 pt/s), the per-glyph flight into the island, and tap, drag, speed and close.
- **`ChatTeleprompterIslandController`** (new) hosts it in the global overlay above the recorder and hides the status bar
  while it is open.
- **`ChatControllerTeleprompter.swift`** (new) holds `ChatTeleprompterSession`: when the item is offered, taking the script
  out of the composer once the recorder has really started, and giving it back on cancel.
- **Send menu** (`ChatSendMessageContextScreen`, `ChatSendMessageActionSheetController`,
  `ChatMessageDisplaySendMessageOptions`): the **Video Prompter** item, as an optional callback.
- **Recording** (`ChatControllerMediaRecording`, `ChatController`): starts the session, presents the island, collapses it on
  pause, finishes on send or cancel, and keeps the script as the chat's draft meanwhile.
- **Recorder** (`VideoMessageCameraScreen`, `VideoMessageCameraLayout`): a `topContentInset` that moves the round preview
  below the island. The recorder's layout is now pure functions, covered by `VideoMessageCameraLayoutTests`.
- **`DeviceMetrics`**: the iPhone 18 Pro island frame, measured on the simulator.
- **`Localizable.strings`**: one key, `Chat.SendMessageMenu.VideoPrompter`.

Nothing changes on the network, in the database or in the chat history: the recipient gets a standard video message.

The full write-up is in [`docs/video-prompter.md`](docs/video-prompter.md).

## Status

Builds and works. Built with `Make.py` for the simulator and tested on the **iPhone 18 Pro** simulator (iOS 27): motion
was checked frame by frame from screen recordings. The recorder's layout is also checked by unit tests on iPhone 18 Pro and
**iPhone SE (3rd generation)**: with the teleprompter, flip camera, flash, pause, the recording bar and Send keep the
frames of an ordinary recording, and the round preview overlaps none of them (15 tests pass).

**Devices without a Dynamic Island:** there is no cutout to grow from, so the black surface drops in from above the top
edge, and read lines fade out at the top instead of flying into the island. Everything else works the same. This path
follows from the code and was not tried on such a device. The iPhone 18 Pro Max uses the iPhone 16 Pro Max island
geometry until it is measured.

## Applying the change

`changes.patch` is the difference from the official Telegram-iOS master at commit
`24638bc69bd083981b178dd1e7f921eebbf7fc46`. From a checkout of that commit, with submodules:

```
git apply --check changes.patch
git apply changes.patch
```

Then build as described in the Telegram-iOS README. The patch touches 13 files (+1759 / −25): three new files in
`TelegramUI`, the send menu, the chat's recording code, the round video recorder and its tests, `DeviceMetrics` and one
localized string. No `BUILD` files change.

## About

An unofficial change to the open-source Telegram-iOS client, made as a design and engineering exercise. It is not
affiliated with, endorsed by or connected to Telegram.
