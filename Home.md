# About shrinkray

Have you ever tried to send a video into Discord and been hit with the "Your files are too powerful!" message? This was something that I found constantly annoying, so I initially created shrinkray to address this issue, and now shrinkray has other uses too.

Compression is achieved using [FFMPEG](https://ffmpeg.org), shrinkray can automatically calculate the bitrate needed, and will encode your video at this bitrate to reduce the file size.

You are also able to configure a number of settings by opening the shrinkray.py file in Notepad, or any text editor. Each settings has a brief explaination above it.

Videos can be stored locally, or downloaded directly from platforms such as YouTube, Reddit, Twitter, etc with the help of [yt-dlp](https://github.com/yt-dlp/yt-dlp).

It works best with videos 1-2 minutes long, compressing to 8MB.