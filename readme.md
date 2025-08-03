# YouTube to MP3 Downloader (yt2mp3.py)

A simple Python script that downloads the best audio quality from a YouTube video and converts it to MP3 at 320kbps using yt-dlp and ffmpeg.

## Features
- Downloads best available audio stream.
- Converts audio to MP3 (320kbps).
- Automatically names file after the YouTube video title.
- Simple command-line usage.

## Requirements
- Python 3.x
- yt-dlp
- ffmpeg (installed on your system)

## Installation

1. Install yt-dlp:
    pip install yt-dlp

2. Install ffmpeg:
    - Download from: https://ffmpeg.org/download.html
    - Add ffmpeg/bin to your system PATH (Important)

## Usage

    python yt2mp3.py <YouTube_URL>

Example:

    python yt2mp3.py https://youtu.be/VIDEO_ID

The script will:
- Download the best audio stream.
- Convert it to MP3 at 320kbps.
- Save it in the current folder as <Video Title>.mp3