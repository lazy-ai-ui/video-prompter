# Video Prompter: a Dynamic Island teleprompter for round video messages

## Goal

People re-record round video messages because they look away at notes or forget what they meant to say. Video Prompter
lets them type the script in the chat's text field first, then record while the script scrolls in a black surface that
grows out of the Dynamic Island, right under the front camera. Their eyes stay on the lens.

Scope: round video messages only. The recipient gets an ordinary video message: nothing changes on the network, in the
database or in the chat history.

## Flow

### 1. Entry point

With text in the composer, the Send button's long-press menu (next to *Send Without Sound* and *Schedule Message*) has a
new item, **Video Prompter**, with the input panel's video icon.

It is offered only when a round video can be recorded and sent here: voice and video messages are available, the text is
not just whitespace, no recording or recorded draft is in progress, no message is being edited or forwarded, it is not the
scheduled-messages list, and the group or channel does not ban round videos.

### 2. Recording starts

Tapping the item:

- plays a medium haptic;
- starts a round video recording through the existing recorder, already **locked** (no finger on the button);
- once the recorder has passed all its checks (permissions, calls, disk space), takes the script out of the composer and
  dismisses the keyboard. If the recorder never starts, the text stays in the composer as it was;
- presents the teleprompter surface in the global overlay, above the recorder.

While recording, the script still counts as the chat's draft, so leaving the chat does not lose it.

### 3. The island opens

The surface is pure black (`#000000`) in both light and dark themes. Its collapsed frame is the Dynamic Island frame that
`DeviceMetrics` reports for the device, so it looks like the island itself is growing. An app cannot draw inside the
island, so the surface only overlays it.

- Opening: width first, then height, on two damped springs with a slight bounce (about 3% of the way).
- The script fades in and rises into place once the surface's height is most of the way open; scrolling starts 0.6 s
  after the surface settles.
- The expanded surface covers the status bar's row, so the status bar is hidden meanwhile.
- The round camera preview moves down, below the expanded surface. The recorder's other controls (flip camera, flash,
  pause, the recording bar, Cancel and Send) stay exactly where an ordinary recording puts them.

The iPhone 18 Pro island frame in `DeviceMetrics` was measured on the simulator, so the collapsed surface sits on it
pixel for pixel. The iPhone 18 Pro Max keeps the iPhone 16 Pro Max geometry for now.

### 4. Reading

- The script is wrapped into centered lines and scrolls up at 28 pt/s, driven by a display link.
- Lines in the reading zone are flat and fully opaque.
- When a line crosses the top of the reading zone, its glyphs peel off one by one, starting from the center of the line,
  and fly along curved paths into a point under the island, darkening and fading as they go ("pulled into the island").
  Glyph bitmaps are prepared in the background while the line is still being read, so the crossing costs no frame.
- With Reduce Motion on, lines simply fade out at the top, with no distortion.

### 5. Controls inside the island

- **Tap the text:** pause or resume scrolling, with a light haptic. Speed eases down and up so the text never jerks.
  While paused the text dims and the speed pill turns into a pause indicator.
- **Drag up or down:** scrub the script by hand. Auto-scroll waits while the finger is down.
- **`1×` / `1.5×` pill** (bottom right): reading speed, with a light haptic.
- **`×`** (bottom left): closes the teleprompter. The recording goes on.

Only the surface takes touches; everything else on screen stays with the recorder.

### 6. Pausing the recording

Pausing the recording with the recorder's own pause button returns the surface into the island. Resuming opens it again
at the same place in the script.

### 7. Finishing

- **Send:** the video message goes out through the normal pipeline. The surface returns into the island (script fades
  out, then height and width spring back) and the script is discarded.
- **Cancel or delete:** the surface returns into the island and the script goes back into the composer, unless something
  else has been typed there meanwhile.

## Devices without a Dynamic Island

The layout reports no island, so the collapsed frame sits above the top edge and the surface drops in from there instead
of growing out of a cutout. Lines fade out at the top instead of being pulled into the island. This path follows from the
code; it was not tried on such a device.

## Implementation

New files:

| File | What it holds |
|---|---|
| `submodules/TelegramUI/Sources/ChatTeleprompterIslandNode.swift` | The surface: geometry (`ChatTeleprompterIslandGeometry`), the open/close springs, the line layout and glyph "vacuum", the display-link scroll, tap, drag, speed and close |
| `submodules/TelegramUI/Sources/ChatTeleprompterIslandController.swift` | Hosts the surface in the global overlay, hides the status bar while it is open, collapses/expands it on recording pause |
| `submodules/TelegramUI/Sources/Chat/ChatControllerTeleprompter.swift` | `ChatTeleprompterSession` (pending → recording → sent), when the item is offered, taking the script out of the composer and returning it |

Changed files:

| File | Change |
|---|---|
| `submodules/ChatSendMessageActionUI/Sources/ChatSendMessageContextScreen.swift`, `ChatSendMessageActionSheetController.swift` | The **Video Prompter** menu item, passed in as an optional callback |
| `submodules/TelegramUI/Sources/Chat/ChatMessageDisplaySendMessageOptions.swift` | Offers the item when `canStartVideoPrompter` |
| `submodules/TelegramUI/Sources/Chat/ChatControllerMediaRecording.swift` | Prepares the session before the recorder starts, gives the recorder the top inset, collapses/expands on pause, marks the session sent |
| `submodules/TelegramUI/Sources/ChatController.swift` | The session property; presents the island when recording starts and finishes the session when the recorder goes; keeps the script as the saved draft |
| `submodules/TelegramUI/Components/VideoMessageCameraScreen/Sources/VideoMessageCameraScreen.swift` | `topContentInset`: places the round preview below the expanded surface |
| `submodules/TelegramUI/Components/VideoMessageCameraScreen/Sources/VideoMessageCameraLayout.swift` | The recorder's layout as pure functions (container height, preview frame, flip/flash positions), so it can be tested |
| `submodules/TelegramUI/Components/VideoMessageCameraScreen/Tests/VideoMessageCameraLayoutTests.swift` | Layout tests for iPhone 18 Pro and iPhone SE (3rd generation) |
| `submodules/Display/Source/DeviceMetrics.swift` | Measured iPhone 18 Pro Dynamic Island frame |
| `Telegram/Telegram-iOS/en.lproj/Localizable.strings` | `Chat.SendMessageMenu.VideoPrompter` |

### Notes

- **Animation timing.** The open and close springs are added with a delay relative to the commit of the transaction,
  not an absolute `beginTime`: the recorder presented together with the surface can hold the main thread for a few
  hundred milliseconds, which would otherwise use up the delay before the first frame.
- **The recorder's controls.** The recorder reads the input panel's frame once, when it is created. Right before that the
  composer is emptied and laid out again at once, so the controls are placed for the one-line panel of an ordinary
  recording, not for the taller panel that held the script.
- **Status bar.** Showing it again after the close is deferred until the surface is back in the island, since that relays
  out the navigation controller and cost the close its first frame.
- **No new modules or BUILD changes.** The new files sit in existing modules whose `BUILD` files glob their sources.

## Verification

- Built with `Make.py` for the simulator (debug, arm64) and run on the iPhone 18 Pro simulator, iOS 27, light theme.
- Motion checked frame by frame from screen recordings: the collapsed surface lands on the island, open and close
  springs, the script's fade-in, the glyphs' flight, pause and resume.
- `VideoMessageCameraScreenTests` (15 tests) pass. On iPhone 18 Pro and iPhone SE (3rd generation) they check that, with
  the teleprompter, flip camera, flash, pause, the recording bar and Send have the same frames as in an ordinary
  recording, and that the round preview overlaps none of them.
