# Ocarina of Time

Ocarina of Time is a browser-based music library and installable Progressive Web App (PWA). The Electron desktop wrapper has been removed; install the app through Chrome, Edge or Safari instead.

## 1. Put the app online (GitHub Pages)
1. Upload everything in this folder to your GitHub repository (replace the old files) and commit. This includes the `sounds` folder, which holds the songs the logo plays.
2. New repository? **Settings → Pages → Deploy from a branch → main → / (root)**.
3. Open `https://YOUR-USERNAME.github.io/REPO/` online once, then install it:
   - **Windows:** install icon in the Edge or Chrome address bar.
   - **iPhone:** Safari → Share → **Add to Home Screen**. If an old icon is there, delete it first.

## 2. Set up syncing over your home Wi-Fi

Your PC runs a small server that keeps your songs, playlists, tags, ratings, favourites, play counts and cover art. Each device syncs with it when the app starts (or via ⋯ → Sync now) while you're on your home Wi-Fi and the PC is on. Away from home nothing syncs and the app works as normal.

### One-time setup on the PC
1. Install **Python 3.8+** from python.org (tick "Add to PATH").
2. Keep everything in this folder together on your PC (`server.py` also needs the `sounds` folder and the app files).
3. Open a terminal in the folder and run: `python setup_https.py`
   - It installs the free tool mkcert using winget if needed. If it asks you to reopen the terminal and run it again, do that.
   - Click **Yes** if Windows asks to trust the certificate.
4. Run `python server.py` (or double-click `start-server.bat`). If Windows asks about the firewall, tick **Private networks** and allow.
5. The window shows your **phone address**, **certificate page** and **access token**. They are also saved in `ocarina-data/connection-info.txt`.

To start the server automatically with Windows: press Win+R, type `shell:startup`, and put a shortcut to `start-server.bat` there. Right-click the shortcut, choose Properties, and set **Run** to **Minimized** so the window stays out of the way.

### On the PC browser
Open `https://localhost:8765`, then use **Settings → Sync**: enter `https://localhost:8765` and the access token. You can install this browser app as a PWA from Chrome or Edge if you prefer an app-like window.

### On the iPhone (once, on your home Wi-Fi)
1. In Safari, open the **certificate page** address from the server window (like `http://192.168.1.20:8766`), tap **Download certificate**, and tap **Allow**.
2. Open **Settings → Profile Downloaded → Install**.
3. Go to **Settings → General → About → Certificate Trust Settings** and switch the new certificate on.
4. In the app: ⋯ → **Sync settings**. Enter the phone address (like `https://192.168.1.20:8765`) and the token.

You can list more than one address, separated by commas (for example the IP and the `.local` name). The app uses the first one that answers.

### Tips and troubleshooting
- Your PC's address can change. In your router's settings, reserve a fixed address for the PC (look for "DHCP reservation"). If it does change, run `python setup_https.py` again and update the address in the app.
- **Download songs to this device** (Sync settings): switch it off on a phone with limited space. Songs then show a cloud icon and stream from your PC while you're home.
- The first sync uploads everything from the device that has the music, which can take a while. Keep the app open.
- After the first sync, only what changed is sent in each direction, so syncing is quick even with a large library. If two devices ever seem out of step, use **Settings → Sync → Full resync** to compare everything again.
- Cover art is stored once per distinct picture, so an album with 60 tracks keeps one copy of its cover instead of 60. The first time you open the updated app it moves existing covers into the shared store (you'll see "Optimising cover art"), and the server tidies up its old per-song cover files on the next sync.
- Deleting a song or playlist on one device deletes it on the others at their next sync. If two devices edit the same thing, the most recent change wins.
- Treat the token like a password. Anyone on your Wi-Fi who has it could read your library.
- "Server not reachable": check the server window is running, both devices are on the same Wi-Fi, and your router isn't blocking devices from talking to each other ("client isolation" or "guest network").
- If sync works on your iPhone but your PC browser blocks it, open the app from `https://localhost:8765` on the PC instead of GitHub Pages.

## 3. Backups
**Settings → Backup → Export backup** saves your playlists, favourites, ratings, play counts, artwork and any alternate key art retained during the artwork migration. With sync on, the `ocarina-data` folder on your PC holds a full copy of everything, including the audio.

## 4. Collections and series
Each collection is a game page: a full-width hero, then the music, then optional sections that only appear once you fill them in.
- **Collection settings** (the gear on a collection) has four tabs: **Details**, **Game world**, **My experience** and **Related games**. Save applies everything you changed. Related-game links save straight away.
- **Series settings** are available from the gear on a series hero. You can edit the series name, description, details and artwork, or delete the series. Deleting a series leaves its collections in your library and removes their series assignment; the series can be restored from Trash.
- Collections and series each have one **Collection background artwork** image. During the first launch after this update, the image that was previously displayed as the background is kept. If both the old background artwork and key art existed, the other key-art image is preserved in a migration backup and included in exported backups. Playlist-specific background artwork is unchanged.
- Background artwork can be repositioned horizontally and vertically and zoomed/cropped in its settings.
- **My experience** is your own record of the game (status, rating, dates, playtime, notes). It never affects song ratings or listening stats.
- **Related games** links are two-way: a Sequel on one page shows as a Prequel on the other. A link to a collection in the trash is hidden until you restore it.
- **Console icons:** Settings → Console icons. An icon is shared by every collection that uses that console.
- **Syncing:** the game world, my experience and related games each sync separately, so notes written on one device and a rename on another are both kept. If two devices edit the *same* section before syncing, the most recent edit wins. Settings → Sync now shows connection status, last successful sync, file-transfer progress and actionable connection errors.

## 5. Playlist ordering
- On a collection page, use **Reorder** in the Playlists section to set an order specific to that collection.
- On the main Playlists page, use **Reorder** to set a separate library-wide custom order, then select **Custom order** in the sorting menu. The Playlists page has its own sorting preference, separate from Explore.
- These custom orders are stored with the list records and sync between devices.

## 6. Soundtrack radio and visualiser
- **Soundtrack radio:** open the full-screen player, choose Related mix, Same game, Same series or Entire library, then select **Start soundtrack radio**. Radio builds a temporary queue using game/series membership, artist and in-game artist, album, shared tags, and measured BPM (including half/double-time relationships). It keeps extending the queue as you listen and does not create or modify a saved playlist. Use **Stop soundtrack radio** to stop generating new recommendations; already queued tracks remain.
- **Audio visualiser:** a single spectrum appears automatically in the expanded player, directly beneath the volume control. It has no panel, heading or mode selector. Each bar uses a solid colour sampled across the current cover artwork, with a subtle darkening shade towards the bottom. On wider screens its bottom edge aligns with the cover artwork without changing the original artwork or control positioning. It uses the same Web Audio pipeline as volume levelling and only animates while the expanded player is open. The radio mix scope is saved locally on each device.

## 7. Aliases, in-game artists and tempo
- **Playlist aliases:** in a playlist, open a song's ⋯ menu → **Set alias in this playlist…** (or use Edit info, which shows an alias box when you open it from a playlist). The alias appears under the song's title in that playlist only. It is stored on the playlist, so the same song in another playlist is unaffected.
- **In-game artist:** Edit info has an **In-game artist** box for the fictional band or performer. It shows in gold after the real artist, is searchable, and can be set on many songs at once with Select → Edit.
- **BPM:** each song's tempo is measured from the audio in the background (your PC measures the whole library, phones measure the song that is playing) and syncs between devices. Type your own value in Edit info to override it. Free-time or ambient songs are marked as having no steady tempo. See Settings → Tempo (BPM).
- **Smart playlists** can limit songs to a tempo range, optionally matching half-time and double-time too. Playlists and collections can also be sorted by BPM.
- No change to `server.py` is needed for any of this.


## Latest visual refinement

- Prevented one-pixel seams at the lower edge of cropped hero artwork by adding a small internal overscan.
- Strengthened the final hero fade so artwork blends fully into the application background.
- Changed the page-entry animation to a fade-only transition to avoid transient compositing lines during navigation.

### Latest player visualiser update

The expanded player now shows a single spectrum visualiser directly beneath the volume control. The visualiser is frameless and has no heading or style selector. Each bar uses a solid colour sampled across the current track's cover artwork, interpolated smoothly from left to right, with a subtle darkening overlay towards the bottom. On wider screens, the spectrum aligns with the lower edge of the cover artwork.


## 8. Time-of-day mix and per-game themes
- **Time-of-day mix:** Home shows a "Morning / Afternoon / Evening / Night mix" tile beside Browse soundtracks, Surprise me and Random soundtrack, and as the last slide of the featured banner. Opening it shows a playlist-style page with Play, Shuffle, Refresh and Save as playlist. Songs are chosen by tempo (BPM, including half and double time), the moods, themes and energy of the playlists they belong to, and your ratings. The mix stays the same while the period lasts, changes when the period changes, and differs from day to day. **Refresh** reshuffles it. Set when each period starts in **Settings → Time of day mix**.
- **Per-game themes:** each collection gets an interface palette generated from its artwork (dark and light versions). It is applied to the collection page and to the player bar, side panel and full screen player while that game's songs play. In a collection's settings, **Visual theme** lets you choose Automatic, Custom colours (accent, background, cards) or Standard. Custom colours define the dark palette; light mode uses a matching light palette built from the accent. Turn all game themes off in **Settings → Game themes**.
- No change to `server.py` is needed. Themes sync with the collection record.
