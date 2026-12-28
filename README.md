# save-a-link

Paste a link, get the best-quality MP3 or MP4. A Claude artifact that runs yt-dlp and ffmpeg locally.

## What it does

One link field and two formats. Files land in `~/Downloads`. Their names end in `(audio)` or `(video)`, so
saving one format never replaces the other.

- **MP3**: best available audio, converted to 320 kbps.
- **MP4**: highest resolution, then highest frame rate. H.264/AAC is preferred only when it ties.

Your own yt-dlp settings and plugins are ignored, so nothing else can change what the app runs.

It works with any site yt-dlp supports. Only download things you have the right to.

## Prerequisites

- macOS
- The Claude desktop app
- `brew install yt-dlp ffmpeg deno`

## Setup

1. Publish `index.html` as a Claude artifact with the `desktop` capability (ask Claude to do it).
2. Open the artifact in the Claude desktop app and choose **Install as app**.
3. On the first download, allow full access. The app needs it to run yt-dlp and write files.

## Troubleshooting

- Downloads suddenly fail: `brew upgrade yt-dlp`. Sites change often.
- A 1440p or 4K file won't open in QuickTime: it is probably VP9 or AV1. Use VLC or IINA.
- YouTube links fail or look low quality: `brew install deno`. yt-dlp needs it for YouTube.
- "This link needs you to be signed in": click **Use Chrome login** (or another browser). yt-dlp then reads that
  browser's cookies on your computer for that one download. macOS may ask for Keychain access. Safari also needs
  Full Disk Access for the Claude app.

## Uninstall

Delete the installed app. Your downloads stay where they are. Cancelling a download deletes its partial files. One that
failed, or was still running when you closed the app, can leave some in `link-saver` inside your Mac's temp folder. To
clear those, quit the app and run `rm -rf "$(getconf DARWIN_USER_TEMP_DIR)link-saver"`.

## Credits

[yt-dlp](https://github.com/yt-dlp/yt-dlp) and [ffmpeg](https://ffmpeg.org). The font is
[Familjen Grotesk](https://github.com/Familjen-Sthlm/Familjen-Grotesk), bundled under the
[SIL Open Font License](fonts/LICENSE-familjen-grotesk.txt).

## Repo security

Every pull request is scanned for secrets and linted. What runs: [docs/repo-security.md](docs/repo-security.md).

## License

MIT, see [LICENSE](LICENSE).
