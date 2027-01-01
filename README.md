# My Video Library

A responsive, single-page video library built with plain HTML, CSS and JavaScript. No framework, build step, account or server is required.

## Features

- Search by title or video details, and sort by title or recent activity.
- Save favorites with the star button and revisit recently opened videos.
- Open videos in a distraction-free player, with a reload button and keyboard dismissal.
- Responsive layouts for phones, tablets and desktops.
- Favorites and recent activity are stored locally in the current browser. They do not synchronize across devices, and recent activity is not playback progress.

## Run locally

Open `index.html` in a modern browser, or serve the repository with any static web server. GitHub Pages can serve this project directly.

## Manage the collection

Edit the `videos` array in `index.html`. Each item has a unique, stable `id`, a `title`, optional `duration` (a short source or detail label), and an `embedUrl` on a trusted HTTPS video host that permits embedding. Keep each ID unchanged when editing its title or source, so saved favorites and history remain associated with that entry.

Only add videos you own or have permission to share. This repository is public; anyone can read the embed URLs in its source.

## Playback

The site embeds the hosting provider's player only when a video is opened and removes it when closed. The iframe restricts popups, top-level navigation and downloads. Actual streaming, fullscreen support and compatibility depend on the third-party host and browser. Some providers may reject embedded or sandboxed players.
