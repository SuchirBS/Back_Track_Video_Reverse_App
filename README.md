# Backtrack

**Use the app:** [backtrack-138.netlify.app](https://backtrack-138.netlify.app/)

A free, mobile-friendly web app for reversing video and audio. Preview the reversed result before downloading it. Media processing runs locally in the browser; files are not uploaded to a server.

## Features

- Reverse video with or without its audio, or reverse audio files.
- Preview and download the result.
- Choose High (up to 1080p), Balanced (up to 720p), or Small (up to 480p) video quality.
- Process long clips in sections to reduce peak memory use.
- Responsive layout and touch-friendly controls for phones.

## Run locally

Serve this directory from a local web server (the app loads FFmpeg WebAssembly from a CDN and uses a same-origin worker file):

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000> in a recent browser. Keep the tab open while processing. Available memory and browser codec support limit the size and length of files a device can handle.

## Deploy to Netlify

Deploy this directory as the site publish directory. No build command is required. The `ffmpeg/` worker files must remain at the same relative path as `index.html`.

## Third-party files

The FFmpeg worker support files retain their upstream license in [`ffmpeg/LICENSE`](ffmpeg/LICENSE).
