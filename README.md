# Find Me

Lost your friends at a festival with zero signal? Drop your exact spot, send it however you can, and they walk to you with a giant arrow. When they get close, your screen becomes a color beacon for the last meters. One offline file.

**Live:** https://gutirodrii.github.io/find-me/

- **Hackathon:** Minimalist Hack (Devpost)
- **Track:** Offline Survival
- **Size:** one `index.html`, **31,947 bytes** (31.2 KB; 11.2 KB gzipped). No dependencies, no CDN, no external fonts, no network requests.

## How it works

1. **I'm here.** The app watches GPS for about 10 seconds and averages the readings, weighting each by 1/accuracy² and throwing away anything worse than ±50 m. You see the accuracy improve live. Add a note ("front of the sound tower, red t-shirt"). Your spot gets a beacon color pair, for example YELLOW/BLUE.
2. **Send it** by whatever works:
   - **SMS.** At festivals, texts often get through when data doesn't. The message is plain ASCII with the coordinates written out.
   - **Share** (WhatsApp, Telegram…) when there is data.
   - **Link.** The spot lives in the URL hash (`#p=...`) and imports itself when opened.
   - **File.** The app saves a copy of itself with your spot baked in. Send it by AirDrop, Bluetooth or Nearby Share: no internet needed on either side. Opening it opens your spot.
   - **Paste.** Without data the link can't load, but the app may already be on the phone. Paste any message with "lat, lon" in it (a forwarded SMS, for example) and it imports. If the SMS text names the colors, those come along too.
3. **Find them.** A giant arrow points at the spot (bearing to target minus phone heading), with the distance in meters and a warmer/colder hint based on whether the distance shrank over the last 5 seconds. When the distance drops under the combined GPS error (or 20 m), the screen switches to "You're close. Look for the beacon." and shows the two colors to look for.
4. **Beacon.** Full screen, alternating the spot's two colors 2.5 times a second (under the 3 flashes/s photosensitivity limit; 1/s with reduced motion). Light only, no sound. Keeps the screen awake. Tap to stop.
5. **Walk back.** "Save where I am" pins the table, the tent, the spot in front of the stage. Walk back later with the same arrow. Every spot, yours and received, is saved on the phone with its name and time, and can be deleted.

## Run it

Open https://gutirodrii.github.io/find-me/ on your phone, or serve the folder locally:

```
python3 -m http.server 8000
# open http://localhost:8000
```

Location needs a secure context (`https` or `localhost`). GPS itself needs no internet, only a view of the sky.

## Honest limits

- **No live tracking.** Without a network, browsers can't send data from one phone to another. You share a spot, and they walk to that spot. If you move, send a new one.
- **GPS is off by 5–20 m in crowds,** more near tall structures. That's why the app stops pretending at that range and hands over to the color beacon.
- **Compass:** iOS needs a tap to allow motion access. Some phones and desktop browsers have no compass. Then the app uses your walking direction from GPS, or tells you the direction in words ("Walk northeast").
- **The shared file** is the whole app. On Android it opens in the browser. On iPhone, a downloaded HTML file may open in a preview that doesn't run the app; open it in Safari or use the paste option.
- Accuracy shown for a pinned spot is the best single reading, not a statistical promise.

## Built with

Vanilla HTML, CSS and JavaScript. Geolocation API, DeviceOrientation, Screen Wake Lock, Fullscreen, Web Share, localStorage. Haversine distance and initial-bearing formula.

## License

MIT
