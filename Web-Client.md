# Web client

A RustDesk client that runs in the browser. Connect to a device from the console
without installing anything locally.

It is a from-scratch TypeScript implementation of the RustDesk wire protocol —
rendezvous, relay, NaCl handshake, login — not a WASM port of the desktop client.
To devices running RustDesk 1.5 it also connects over WebRTC (*since 1.17.0*);
see [below](#webrtc).

## Requirements

**HTTPS is recommended, not required.** Over HTTPS the client uses WebCodecs and
can decode VP8, VP9, H.264, H.265 and AV1 with hardware acceleration. WebCodecs
is restricted to secure contexts, so over plain `http://` the client falls back
to H.264 through Media Source Extensions, which is not. The fallback is
automatic; it is limited to H.264 and reports no per-frame statistics.

**Frame rate.** Over HTTPS the remote screen runs at up to 30 fps (*since
1.16.0*). Before that the browser acknowledged every frame before the next was
sent, which held it to about one frame per round trip through the relay, roughly
10 fps. The plain-HTTP fallback still works that way.

`http://localhost` counts as a secure context, so local evaluation gets the full
path. See [Web client and HTTPS](Web-Client-Requires-HTTPS).

You also need the `wss://` bridge to your RustDesk server's WebSocket ports
reachable from the browser. See [Reverse proxy and
TLS](Reverse-Proxy-and-TLS).

**Browser:** best in Chrome or Edge. The desktop stream requires WebCodecs.

The client connects with the ID server and key saved in **Settings → Server**.
*Since 1.10.0; before that it read only the environment variables, so a key
changed in Settings did not reach it.*

## What it does

- **Screen** — hardware-accelerated video via WebCodecs (VP8, VP9, H.264, H.265
  and AV1 as the browser supports them)
- **Audio**
- **Keyboard and mouse**, including Ctrl+Alt+Del. Since 1.16.0, Windows and
  Linux hosts on RustDesk 1.2.0 or later get the desktop client's map mode: the
  browser sends the physical key and the host's own layout types the character,
  so AltGr, dead keys and punctuation work on non-US layouts. With different
  layouts on each side, pick **⋯ → Keyboard → Translate characters**.
- **Clipboard** both directions
- **Multi-monitor** switching
- **Session statistics**
- **File transfer** — a dual-pane manager inside the session: browse the remote
  filesystem, send and receive files and folders with progress, resume-aware
  digests, conflict prompts and drag-and-drop. Uses the File System Access API on
  Chromium; falls back to a picker and the Downloads folder elsewhere. It signs
  in on the desktop session's password, so it works after a RustDesk 1.5 host
  has rotated its one-time password (*fixed in 1.16.0*).

Since 1.8.0, session controls matching the desktop client:

- **Remote power and security** — restart the remote device, request elevation,
  privacy mode, block the host's own input, lock after disconnect, and since
  1.9.0 [lock the screen](#lock-remote-screen)
- **Display** — change the remote resolution, virtual displays, codec, quality
  and FPS, remote cursor behaviour
- **Remote terminal** — text terminal sessions, shown only when the device
  supports them; output is bounded and control-sequence-stripped. Since 1.18.0
  it also opens on its own, without a desktop session; see
  [Terminal from the device list](#terminal-from-the-device-list)
- **Camera viewing** — likewise only when the device advertises it
- **Local recording** — record the session in the browser; the file downloads
  locally and is never uploaded
- **Fullscreen** — the bars slide off-screen; a small arrow at each screen edge
  brings them back, so nothing steals the pointer from the remote desktop.
  Since 1.11.0 the button sits in the toolbar next to the monitor selector. It
  is hidden in browsers without fullscreen support, such as Safari on iPhone.

**View only**, in the toolbar, stops everything you do from reaching the remote
device: mouse, keyboard, clipboard sends and the remote terminal. Turning it on
closes an open terminal. The picture, audio and voice calls carry on.

**Custom scale**, in the toolbar's scale menu, draws the remote screen at 25 to
400 % of its own pixels. Set it with the slider or type a number. 100 % is one
remote pixel per screen pixel, whatever the display scaling or browser zoom. On
a narrow window it is under **More options**, and on a touch screen it follows
the pinch zoom. It is remembered like the other display settings. *Since
1.24.0*, contributed by [jvengin](https://github.com/jvengin) (#202).

For touch screens the dock at the bottom has two input modes. In **Pointer**
mode a touch acts as a pressed mouse button. In **Touch** mode a drag moves the
cursor, a tap clicks and a long press right-clicks.

## Phones and tablets

*Since 1.21.0.*

On a phone the top bar and dock make way for one bar of controls, at the
bottom in portrait and at the side in landscape, so it never covers the remote
screen. It holds the keyboard, extra keys, input mode, zoom, fullscreen,
**More** and disconnect. **More** opens a sheet with the rest: clipboard,
files, chat, details, view only, and which side the bar sits on.

- **Input modes.** **Touch** (the default on touch screens): tap clicks, drag
  drags, a long press or two-finger tap right-clicks, two fingers scroll, and a
  pinch zooms the remote screen, not the page. **Trackpad**: slide to move a
  cursor of your own, tap to click where it is, tap then drag to drag. When
  zoomed in, the view scrolls once the cursor nears the edge. The choice is
  remembered.
- **Keyboard.** The keyboard button opens the phone's own keyboard. Text goes
  to the device as text, so any script and emoji work. A three-finger tap also
  opens it. Keyboard suggestions are off by default for more room; **More**
  turns them back on. In landscape an optional compact keyboard (Latin letters
  only) leaves more of the picture visible.
- **Extra keys.** Esc, Tab, Ctrl, Alt, Win, arrows, F1 to F12 and shortcuts
  such as Win+R and Ctrl+Alt+Del. Tap a modifier for the next key only;
  double-tap or hold it to lock it.
- **Reconnect.** When the connection drops, for example while Windows switches
  to the sign-in screen, the client reconnects by itself, waiting a little
  longer each time, for up to 5 minutes. A session the device ended on purpose
  is not reconnected.
- **Add to Home Screen.** Safari on iPhone has no fullscreen. **Share → Add to
  Home Screen** opens the web client full screen without the browser bars; the
  client says so once.

## Voice calls

*Since 1.9.0.*

Talk to the person at the remote device. Open the side panel's **Chat** tab and
click **Voice call**. The remote user gets a call request in their RustDesk
client and accepts or declines it. Audio flows both ways only after they
accept; until then the status reads "Waiting for the remote user…". Click
**End call** to hang up. The call also ends when either side hangs up or the
session closes.

Requirements:

- **Chrome or Edge**, on HTTPS or `http://localhost`. The microphone and the
  Opus encoder the client uses are only available there. Elsewhere the button
  is disabled and says so.
- **Microphone permission.** The browser asks the first time.
- **Receive remote audio** on, under **Session media** in the **More options**
  menu. With it off the peer never opens its microphone, so the client refuses
  to start a call.
- **Audio allowed by the device.** A device or
  [strategy](Strategies-(Device-Policies)) that turns audio off blocks calls,
  and switching it off mid-call ends the call.

Your microphone is sent as mono Opus with echo cancellation and noise
suppression. Any microphone sample rate works: the client tells the peer the
rate the encoder actually produces, so a 44.1 kHz microphone decodes correctly.

## Lock remote screen

*Since 1.9.0.*

**More options → Remote controls → Lock remote screen** locks the remote
device's screen at once, the same as the user locking it themselves. The
session stays connected.

It is offered when the device allows keyboard input and **View only** is off.
Unlike most remote controls it also appears for mobile peers.

It differs from **Request lock after disconnect**, which asks the device to
lock when the session ends and gets no confirmation back.

## Remembered settings

*Since 1.11.0.*

Display and media choices carry over to the next session: image quality
(including custom quality), FPS and adaptive FPS, codec, scale mode and custom
scale, the remote cursor options, text clipboard, and audio (receive, mute and
volume). They are
stored in the browser and apply to every device, not one at a time.

**Reset settings to defaults**, at the bottom of the **More options** menu, puts
them back and resets the session you are in.

## Terminal from the device list

*Since 1.18.0.*

The **Terminal** action next to **Connect** in the device list opens a remote
shell in its own browser window, without starting a desktop session first.
Since 1.23.0 it is a full xterm.js terminal: colours, full-screen programs
such as `top` and `vim`, resizing and clickable links. It
shows for Windows, macOS and Linux devices; the device needs RustDesk 1.4.1 or
later.

It signs in on its own, with the same card as a desktop session: the device's
password, **Save password on this device**, and automatic sign-in with a saved
password. **Keep the terminal available after disconnect** leaves the shell
running on the device so the next session picks it back up. **Disconnect**
returns to the card.

The page says why when it cannot open a shell: a wrong password, the device
offline, the device not allowing terminal connections (including a device set
to view only), or a RustDesk version without a terminal.

On Windows, RustDesk can also ask for a Windows username and password before it
opens a terminal. The web client cannot answer that prompt yet and shows the
device's refusal as sent.

To use the same terminal from your own terminal app instead of a browser, see
[rdterm](Community-Tools#rdterm) in Community tools.

## Two-factor codes

*Since 1.18.0.* When a device has two-factor authentication on, the web client
asks for its code after the password, in desktop and terminal sessions alike. A
wrong code can be retried on the same connection. Before 1.18.0 these sessions
failed with "2FA Required".

## Saved passwords

A device's password can be saved for auto-login on subsequent connections. Saved
passwords are hashed, never stored in plaintext.

## Address-book passwords

*Since 1.19.0.* When a device's password is kept in an address book the user
can read, the web client uses it, as the desktop client does. Connect from the
device list then opens the session without a prompt.

- Which entries count: a shared book the user has at least read access to, with
  a password stored on the entry, or the user's own personal book. A shared
  book wins over a personal one. Another user's personal book is never used,
  admins included.
- *Since 1.24.1.* An entry with no password of its own uses its book's
  [default password](Address-Books#default-password-for-a-shared-book). An
  entry's own password wins over a default.
- The browser never gets the password. At the device's login challenge it
  sends the device's salt to the console and gets back the salted hash for that
  device only. It is kept in memory for the session, never saved.
- Each use is in **Logs → Console** as "Password handed to the web client".
- If the device refuses it (the password changed), the page says so and the
  next Connect asks for the password.
- `CORTENDESK_WEBCLIENT_AB_PASSWORDS=false` turns it off; the web client then
  always asks.

## WebRTC

*Since 1.17.0.* To a device running RustDesk 1.5 or later, the web client offers
a WebRTC connection alongside the relay and goes straight to the device when it
can: on a LAN that is machine to machine instead of a round trip through the
relay. The relay remains the fallback.

- On by default. **Settings → Server → Web client uses WebRTC** turns it off.
- See which path a session took in **Session → Details → Transport**: *WebRTC,
  direct*, *WebRTC, through TURN* or *Relay*.
- Browsers on mobile data or behind carrier NAT need a TURN server for WebRTC;
  set **Web client ICE servers** in Settings. Without one they use the relay.
- The browser and the device learn each other's IP addresses.

Full details, including a coturn setup: [WebRTC connections](WebRTC-Connections).

## Turning it off

Set `CORTENDESK_NATIVE_WEBCLIENT=false` to hide the web client. It is **enabled**
by default.

## Policies still apply

Permissions pushed by a [strategy](Strategies-(Device-Policies)) — file transfer,
clipboard, audio and the rest — are enforced by the **device**, not by the
client. Disabling file transfer in a strategy disables it for the web client
exactly as it does for the desktop client.

## Debug logging

Add `?debug=1` to the web client's URL, or run `window.__rdDebug = true` in the
browser console during a session, to log input mapping and display switching
to the browser console. Off by default; it logs every input event.

With `?debug=1` the console also shows the WebRTC exchange as `[rd:webrtc]`
lines: candidates, ICE state, the selected candidate pair, and, when WebRTC is
dropped, each pair with the checks it sent and the answers it got. A pair stuck
at `req 9/0` sent nine checks and heard nothing back.

## Related

- [Web client and HTTPS](Web-Client-Requires-HTTPS)
- [Reverse proxy and TLS](Reverse-Proxy-and-TLS)
- [WebRTC connections](WebRTC-Connections)
- [Strategies (device policies)](Strategies-(Device-Policies))
- [Troubleshooting](Troubleshooting)
