# Spotify Clone

A simple Spotify-like web player UI built with plain HTML, CSS, and JavaScript. It recreates the look and feel of the Spotify Web Player home screen, with a sidebar library, scrollable content sections, and a persistent bottom music player bar.

## Features

- Fixed top navigation bar with logo, search, Premium/Support/Download links, and auth buttons
- Sidebar library panel with playlists and footer links
- Scrollable main content area with sections:
  - Trending Songs
  - Popular Artists
  - Popular Albums & Singles
  - Popular Radio
  - Featured Charts
- Card-based layout for songs, artists, and playlists
- Fixed bottom music player bar with track info, playback controls, progress, and volume
- Dark theme styling inspired by the official Spotify Web Player

## Tech Stack

- HTML5 (index.html)
- CSS3 (styles.css)
- Optional JavaScript for horizontal scrolling and player interactions (script.js)
- Icons from Font Awesome and Google Material Icons
- Google Fonts (Poppins, Roboto)

## Getting Started

1. Clone or download this repository.
2. Open `index.html` directly in your browser, or serve the folder with a simple HTTP server (recommended for consistent asset loading).

Example using Python (if installed):

```bash
cd Spotify-Clone
python -m http.server 8000
```

Then open:

- http://localhost:8000/

## Project Structure

- `index.html` - Main page layout and sections
- `styles.css` - All layout, typography, and theme styles
- `script.js` - Scroll helpers and future interactive behavior
- `assets/` - Images and icons (logo, card images, player icons)

## Notes

- This project focuses on UI; it does not connect to the real Spotify API.
- You can customize the card text, images, and sections in `index.html` and tweak the theme in `styles.css` to better match your design goals.
