# Rogue Dash: setup guide

A live engine dashboard and app launcher for your 2014 Nissan Rogue, running on a Galaxy Tab A9+ in Chrome.

## What's in this folder

| File | What it does |
|---|---|
| `index.html` | The whole dashboard |
| `manifest.webmanifest`, `icons/` | Let you install it like an app, full screen with its own icon |
| `sw.js` | Lets it open with no internet connection |

## 1. Put it online (free, about 10 minutes, one time)

Chrome only lets a page use Bluetooth when the page is served over HTTPS. GitHub Pages gives you that for free.

1. Create a free account at github.com.
2. Click **+**, then **New repository**. Name it `rogue-dash`, set it to **Public**, and click **Create repository**.
3. Click **uploading an existing file**. Drag in everything from this folder, including the `icons` folder. Then click **Commit changes**.
4. Go to **Settings**, then **Pages**. Under "Branch", choose `main` and `/ (root)`, then click **Save**.
5. After a minute or two, your dashboard is live at `https://YOUR-USERNAME.github.io/rogue-dash/`.

To try it before you have the adapter, add `?demo` to the end of the address. It will show fake driving data.

## 2. Install it on the tablet

1. Open the address in **Chrome** on the tablet. Samsung Internet doesn't support Bluetooth for web pages.
2. Open Chrome's ⋮ menu and choose **Add to Home screen**, then **Install**. It now opens full screen like an app.
3. The first time you tap **Connect**, Android asks for **Nearby devices** permission (it may ask for location too). Allow it. Chrome needs this to find Bluetooth devices.

## 3. Connect to the car

1. Plug the OBDLink CX into the OBD port. It's under the dash, to the left of the steering column.
2. Turn the key to ON or start the engine.
3. Open Rogue Dash and tap **Tap to connect** at the top. Pick the OBDLink from the list.
4. The dot turns green and the numbers come alive.

Don't pair the adapter in Android's Bluetooth settings. Rogue Dash connects to it directly.

After the first time, Rogue Dash tries to reconnect on its own when it opens. If your version of Chrome doesn't allow that, just tap the pill at the top.

## Stay connected (no picker every time)

By default, Chrome forgets a web page's Bluetooth permission when the page closes. Two Chrome settings on the tablet make it remember the adapter:

1. In Chrome on the tablet, type `chrome://flags` in the address bar.
2. Search for **Use the new permissions backend for Web Bluetooth** and set it to **Enabled**.
3. Search for **Experimental Web Platform features** and set it to **Enabled**.
4. Tap **Relaunch**.
5. Open Rogue Dash and connect once with the picker.

After that, Rogue Dash reconnects on its own when it opens, when you switch back to it, and when the car starts with the dashboard already open. It waits up to two minutes for the adapter to wake up.

To check it's working, open **Settings → Connection log**. "Looking for remembered adapter OBDLink CX" means it's working. "Chrome setting not turned on" means a setting didn't take, so recheck steps 2–4.

The picker now lists only OBDLink adapters, so it's short even without these settings. If the CX ever doesn't appear, use **Connect (show all devices)** in Settings.

## 4. Make it feel built-in

**Switching apps in split screen.** The left side of the screen holds one app at a time, and the dashboard stays on the right:
- Tap any app button (Maps, SiriusXM, Pocket Casts, YT Music) to open it on the left, replacing whatever was there. A blue outline marks the app currently on the left.
- The blue button at the end shows the icon of the app you used before. Tap it to flip back, for example Maps → SiriusXM → (tap) → Maps → (tap) → SiriusXM.
- Audio apps keep playing in the background when you switch to Maps. Maps navigation should keep running when you switch away. If switching back to Maps ever drops your route, tell me and I'll change how the Maps button opens it.
- If you'd rather the buttons open apps full screen, change **App buttons open** in Settings.

**Keeping the dashboard on the right.** Android decides which side a new app lands on. If the dashboard ends up on the left, tap the handle in the middle of the divider and tap the swap icon (two arrows). After that, app buttons keep replacing the left side. To start with that layout every time, use an app pair (below) saved with Maps on the left and Rogue Dash on the right.

**Split screen with Maps.** Tap the blue **Split view** button. It opens the app you last had on the left (Maps the first time). It asks Android to open Maps beside the dashboard. If Maps opens full screen instead, your version of Chrome isn't passing that request along. In that case, set up split screen with an app pair: open the recent apps view, tap Rogue Dash's icon, and choose **Open in split screen view**. Then pick Maps. Rogue Dash switches to its compact layout automatically. To save the pair, tap the bar between the two apps and choose **Add app pair to**, then **Home screen**. One tap then opens both.

**Start automatically.** Go to Settings, then **Modes and Routines**, then **Routines**, and tap **+**:
- *If:* Charging status is **Charging** (the car powers on the USB charger)
- *Then:* Open app → your Rogue Dash / Maps app pair
- Add a second routine if you like: *If* charging stops, *Then* turn the screen off.

**Sound.** Pair the tablet with your Rogue's radio in Bluetooth settings, the same way you'd pair a phone. Your Pixel can stay paired for calls. Some radios only play audio from one device at a time. If audio jumps between them, turn off "media audio" for the Pixel in the radio's Bluetooth settings on the phone.

**If the tablet has no GPS.** If the GPS Test app showed no satellites, install **Headunit Reloaded** on the tablet and connect your Pixel to it. Then open Rogue Dash settings and change **Maps button opens** to Headunit Reloaded. Maps, SiriusXM, Pocket Casts and YouTube Music all run through Android Auto there, using the phone's GPS.

## Choosing what the tiles show

Open **Settings**. Under **Tiles**, choose what each of the six tiles shows. Tiles 1–4 also appear in split screen. There are 26 choices in four groups:

- **Temperatures:** coolant, CVT fluid, intake air, outside air, catalytic converter
- **Engine:** battery, engine load, throttle, timing advance, manifold pressure, short- and long-term fuel trim, airflow, barometric pressure, check-engine status
- **Fuel:** trip fuel economy, live fuel economy, fuel level, range
- **Trip:** distance, drive time, average speed, top speed, idle time, engine run time, distance since codes were cleared

Range uses the fuel tank size in Settings (14.5 gallons by default; check your owner's manual).

## Scan my car

Once you're connected, tap **Scan my car** in Settings. The dashboard asks your Rogue which standard readings it reports and lists them. A ✓ marks the ones you can put on a tile. Any tile choice your car didn't report gets marked "(not reported)" in the menus. CVT temperature and battery voltage come from other sources, so they won't appear in the scan list.

## Check-engine codes

- **Read check-engine codes** lists any stored codes (like P0420), each with a link to look it up.
- **Clear codes** turns off the check-engine light. You have to tap it twice so it can't happen by accident. Clearing a code doesn't fix the problem behind it. If the problem is still there, the light comes back. Clearing also resets your emissions readiness monitors, so don't clear codes just before an inspection.

## The original six gauges

| Gauge | Source | Notes |
|---|---|---|
| Speed | Car's speed sensor | Usually closer to the truth than the speedometer needle |
| RPM | Engine computer | Arc marks 6,500 to 7,000 RPM |
| Coolant | Engine computer | Normal is roughly 190–220°F once warm. Warns at 225°F, hot at 235°F (you can change these) |
| CVT fluid | Transmission computer (Nissan-specific) | Warns at 210°F, hot at 230°F. Sustained high temps are hard on this CVT |
| Battery | Adapter's voltage reading | About 13.8–14.6 V with the engine running is normal |
| Fuel economy | Calculated from airflow and speed | An estimate; compare it with a fill-up or two to see how close it runs on your car |
| Intake air | Engine computer | Near outside temperature when moving, higher in traffic |
| Engine load | Engine computer | How hard the engine is working |

In split screen, only tiles 1–4 show.

## If something doesn't work

- **"Bluetooth not available":** you're not in Chrome, or the address doesn't start with `https://`.
- **Adapter isn't in the list:** make sure the key is ON and the CX's light is on, and that no other app (such as the OBDLink app) is connected to it.
- **"No answer from the car":** turn the key to ON or start the engine, then tap Connect again.
- **CVT tile stays at "--":** with the engine running, open **Settings → Nissan CVT temperature** and tap **Test all CVT methods now**. Then copy the connection log and send it to me. With the method set to Automatic, the dashboard also tries each method on its own and keeps the first one that works.
- **An app button opens the Play Store instead of the app:** open **Settings**, then **App buttons**, switch that app to the next option (B, then C) and try the button again. If none work for an app, add it to Samsung's **Apps edge** panel instead (Settings, then Display, then Edge panels). Then swipe in from the screen edge to open it from anywhere.
- **Any other problem:** the connection log in Settings shows exactly what the adapter said. Send me a screenshot of it.

## Changing things later

Everything is in `index.html`. To update the dashboard, upload a new copy to your GitHub repository (choose **Add file**, then **Upload files**). The tablet picks it up the next time it's online.
