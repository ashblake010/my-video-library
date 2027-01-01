# My Video Library

A responsive, single-page video library built with plain HTML, CSS and JavaScript. No framework, build step, account or server is required.

## Features

- Search by title or video details, and sort by title or recent activity.
- Save favorites with the star button and revisit recently opened videos.
- Open videos in a distraction-free player, with a reload button and keyboard dismissal.
- Responsive touch layout for phones, tablets and desktops, plus an automatically detected TV layout.
- TV-friendly directional navigation, high-contrast focus outlines, and a remote-operated search keyboard.
- Favorites and recent activity are stored locally in the current browser. They do not synchronize across devices, and recent activity is not playback progress.

## Run locally

Open `index.html` in a modern browser, or serve the repository with any static web server. GitHub Pages can serve this project directly.

## TV and set-top-box use

Open the same GitHub Pages URL in your TV browser or on your phone. The site tries to detect TV browser signatures and wide, non-touch Android devices automatically. On an undetected non-touch device, the first directional key from an unfocused page also enables TV mode. Mobile keeps its regular touch interface.

- **Arrow keys / D-pad:** Move between visible controls and cards.
- **OK / Enter / Select:** Open the focused video or activate its control.
- **Back / Escape:** Close the library player or on-screen keyboard when the browser forwards the key. The video player also uses a same-page history entry so the browser Back action can return to the collection.
- **Favorites:** Move down from a TV video tile to its Save button, then press OK.
- **Search:** Choose Search videos and use the on-screen keyboard with the D-pad. Choose Done when finished.
- **Sort:** Choose the Sort button and press OK to cycle the ordering.
- **In the player:** Choose Focus video controls to pass focus to the external embedded player. Expand/Restore changes the size of the library player; the host can provide its own fullscreen and playback controls.

Device identification is best-effort: some set-top-box browsers report themselves as ordinary Android browsers. Use the **TV mode** switch in the header if detection is incorrect. The switch is saved on that device. Add `?tv=1` to the URL to force TV mode, or `?tv=0` for the standard layout.

Browser and video host support vary. The page cannot intercept remote keys once a cross-origin iframe has focus, nor directly play/pause or seek its video without a documented provider API. Test playback and the Back button on the real device before relying on them.

## Manage the collection

Edit the `videos` array in `index.html`. Each item has a unique, stable `id`, a `title`, optional `duration` (a short source or detail label), and an `embedUrl` on a trusted HTTPS video host that permits embedding. Keep each ID unchanged when editing its title or source, so saved favorites and history remain associated with that entry.

Only add videos you own or have permission to share. This repository is public; anyone can read the embed URLs in its source.

## Playback

The site embeds the hosting provider's player only when a video is opened and removes it when closed. The iframe restricts popups, top-level navigation and downloads. Actual streaming, fullscreen support and compatibility depend on the third-party host and browser. Some providers may reject embedded or sandboxed players.
