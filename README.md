# fs-media

Public drop folder for Forever Sports Media videos and images on their way to social media.
Claude pushes rendered files here so Metricool can download them by URL.

- Files live in `media/YYYY-MM/`.
- Public link format: `https://raw.githubusercontent.com/SteviePFS/fs-media/main/media/YYYY-MM/<file>`
- Everything here is public. Only put content here that is about to be posted anyway.
- A monthly GitHub Action deletes files older than 45 days and squashes history so the repo stays small.
