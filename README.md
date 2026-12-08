# media-scripts

🔨 Media utility scripts

## Installation

```bash
cd ~/projects/ # or any workspace what you use
git clone git@github.com:piecioshka/media-scripts.git

# Bash: please add to `~/.bash_profile`
export PATH="$HOME/projects/media-scripts/bin/:$PATH"

# Fish: please add to `~/.config/fish/config.fish`
set -gx PATH $HOME/projects/media-scripts/bin/ $PATH
```

**TIP**: After changing the shell configuration, restart the terminal to apply the new settings.

## Commands

- [`flv-to-mp4`](bin/flv-to-mp4): Convert FLV files to MP4 format.
- [`heic-to-jpeg`](bin/heic-to-jpeg): Convert HEIC photos (e.g. from iPhone) to JPEG format, many files at once.
- [`mkv-to-mp4`](bin/mkv-to-mp4): Convert MKV files to MP4 format.
- [`mov-to-mp3`](bin/mov-to-mp3): Convert MOV files to MP3 format.
- [`mov-to-mp4`](bin/mov-to-mp4): Convert MOV files to MP4 format.
- [`mp4-to-3gp`](bin/mp4-to-3gp): Convert MP4 files to 3GP format.
- [`mp4-to-gif`](bin/mp4-to-gif): Convert MP4 files to animated GIF format (optional `FPS` and `WIDTH`).
- [`mp4-to-mov`](bin/mp4-to-mov): Convert MP4 files to MOV format.
- [`mp4-to-mp3`](bin/mp4-to-mp3): Convert MP4 files to MP3 format.
- [`resize-pdf`](bin/resize-pdf): Resize PDF files to a specified width and height.
- [`svg-to-pdf`](bin/svg-to-pdf): Convert SVG files to PDF format.
- [`svg-to-pdf2`](bin/svg-to-pdf2): Convert SVG files to PDF format with a different method.
- [`ts-to-mp4`](bin/ts-to-mp4): Convert TS files to MP4 format.
- [`webm-to-mp3`](bin/webm-to-mp3): Convert WebM files to MP3 format.
- [`webm-to-mp4`](bin/webm-to-mp4): Convert WebM files to MP4 format.

## License

[The MIT License](https://piecioshka.mit-license.org) @ 2026
