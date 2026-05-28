# Hologram Call

One-file WebRTC 1:1 call with the filters:
- cyan hologram tint
- scanline tear/glitch
- person cutout

## Process
- This is only a peer-to-peer call.
- The `index.html` page is served over HTTPS either locally or on a public server.
- Both peers connect to the same page using the page address.
- Both peers use the same room name.
- One peer becomes the host, the other joins.
- The page uses the PeerJS library to establish a WebRTC connection using a public signaling server.
- The page uses the Google STUN server to discover the public addresses of the peer.
- The server is used only to establish the connection, then the communication is direct between the browsers.
- The page uses the MediaPipe library to detect the person's face and head.

## How to use

`index.html` must be served over HTTPS (WebRTC + camera/mic require a secure context). Two options:

### Option A: local HTTPS

1. Connect your computer and phones to the same secure Wi-Fi neetwork
2. Configure and run server on you computer
```
make install
make run
```
3. Open `https://<you-computer-wifi-intranet-address>:8000` on both phones and accept the self-signed cert warning.

### Option B: public hosting

**NOT SECURE** GitHub Pages, Netlify Drop, or other similar ways.

### Joining a call

1. On phone A: open the page, type a room name, tap **HOST**.
2. On phone B: open the same URL (the room is also in the `?room=` query), tap **JOIN**.
3. Controls: **MIC** toggles your microphone, **PREVIEW** toggles the self-view, **FULL** toggles fullscreen, **END** hangs up and returns to the room screen.

## Notes

- Works on desktop and mobile browsers (checked on Chrome).
- Mic starts **muted** - tap MIC to unmute.
- Hosted PeerJS signaling is rate-limited but free.
- No TURN server - may fail on very restrictive networks. STUN covers most.

## Hologram box main dimensions

### Pyramid top part side (x8)

```
          57.4025 mm
         +----------+
        /     |      \
       /      |       \
      /       |        \
     /    85.4473 mm    \
    /         |          \
   /          |           \
  +------------------------+
         114.8050 mm
```

### Bottom top part side (x8)

```
  +------------------------+
  |                        |
  |                        | 40.0 mm
  |                        |
  +------------------------+
          114.8050 mm
```

### Acrylic pane holder side (x2):

```
             27.0 / 3.0 / 20.0 mm
         +----------+ +---------+
         |         / /          |
         |        / /           | 25.0  mm
         |       / /            |               100.0 mm
 55.0 mm |      +-+             +-------------------------------------+
         | 17.0 / 3.0 / 30.0 mm                                       |
         |                                                            | 30.0 mm
         |                                                            |
         +------------------------------------------------------------+
                                   150.0 mm
```

The distance between the pane holder sides is about 75.0 mm, but it doesn't really matter as long as it fits the phone.

### Acrylic pane

```
       126.0 mm
  +----------------+
  |                |
  |                |
  |                |
  |                | 177.0 mm
  |                |
  |                |
  |                |
  +----------------+
```
