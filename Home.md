# Contents



# About shrinkray

Have you ever tried to send a video into Discord and been hit with the "Your files are too powerful!" message? This was something that I found constantly annoying, so I created shrinkray to address this issue - and shrinkray has other uses too.

Compression is achieved using [FFMPEG](https://ffmpeg.org), shrinkray can automatically calculate the bitrate needed, and will encode your video at this bitrate to reduce the filesize.

shrinkray can also download videos directly from platforms such as YouTube, Reddit, Twitter, etc with the help of [yt-dlp](https://github.com/yt-dlp/yt-dlp).

shrinkray works best with videos 1-2 minutes long, compressing to 8MB.