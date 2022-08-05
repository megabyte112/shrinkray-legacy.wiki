# About shrinkray

Have you ever tried to send a video into Discord and been hit with the "Your files are too powerful!" message? This was something that I found constantly annoying, so I initially created shrinkray to address this issue, and now shrinkray has other uses too.

Compression is achieved using [FFMPEG](https://ffmpeg.org), shrinkray can automatically calculate the bitrate needed, and will encode your video at this bitrate to reduce the file size.

You are also able to configure a number of settings by opening the shrinkray.py file in Notepad, or any text editor. Each settings has a brief explaination above it.

Videos can be stored locally, or downloaded directly from platforms such as YouTube, Reddit, Twitter, etc with the help of [yt-dlp](https://github.com/yt-dlp/yt-dlp).

It works best with videos 1-2 minutes long, compressing to 8MB.

# Installation

Firstly, install Python either from [their website](https://www.python.org/downloads/), or the [Microsoft Store](https://apps.microsoft.com/store/detail/python-39/9P7QFQMJRFP7).

Now you will need to install [FFMPEG](https://ffmpeg.org/download.html). Download [yt-dlp](https://github.com/yt-dlp/yt-dlp/releases) and save it to the "bin" folder within the downloaded FFMPEG files.

Next, FFMPEG's "bin" folder will need to be added to your system PATH. Here's a brief tutorial on how to do this on Windows:

### 1) Copy the location of FFMPEG's "bin" folder

![image](https://user-images.githubusercontent.com/74556753/183140144-72541884-633e-4bfb-a539-aa9c0156c76a.png)

This will be wherever you extracted FFMPEG to. I saved it to Program Files.

### 2) Open the start menu and search for "Edit the system environment variables"

![image](https://user-images.githubusercontent.com/74556753/183140258-c97361ce-0266-408d-8c14-f3e06220ddfb.png)

### 3) Click "Environment Variables..."

![image](https://user-images.githubusercontent.com/74556753/183140301-a6215fe5-7ca8-4a48-b949-2457e8f6493e.png)

### 4) In the top half, find the "Path" variable and choose "Edit..."

![image](https://user-images.githubusercontent.com/74556753/183140484-0ca5cb3c-4911-4b94-9a9f-c763c3e1de3d.png)

![image](https://user-images.githubusercontent.com/74556753/183140497-a7068e89-60b7-4b8b-8cd0-34245f26222e.png)

### 5) Choose "New" and paste your "bin" folder location

![image](https://user-images.githubusercontent.com/74556753/183140549-d11ca366-0627-4221-b786-cee4359d7c7d.png)

![image](https://user-images.githubusercontent.com/74556753/183140693-9e98c5a0-35b3-44ac-b1d0-7bfe452acba6.png)

### 6) Choose "Ok" on all windows, then run shrinkray!

# First Launch

The first time shrinkray is launched, you will likely need to install dependencies. shrinkray will do this automatically for you using Python's built in "pip" package manager. You may see some warnings or errors during installation, but if you see "Installation complete!", you can assume everything is good.

You will also be warned if FFMPEG or yt-dlp isn't detected.

# Troubleshooting

### FFMPEG can't be found!
Check that FFMPEG's "bin" folder contains 'ffmpeg', 'ffprobe', and 'yt-dlp'. Run through the steps of adding to your system PATH again, you may need to restart your PC.

### I can give a video, but it doesn't work!
Open an issue and include the 'shrinkray.log' from shrinkray's "logs" folder. I'll be happy to figure it out.

### It didn't shrink my video small enough!
This sometimes happens, and I have no idea why - but it seems to be a limitation of FFMPEG or the video codec, not shrinkray. It usually happens with longer videos being compressed to very small sizes. You are able to edit the default target size as a setting within the .py file, and you can let shrinkray ask you for a target file size on every launch. If you're consistently getting too large videos, try decreasing the bitrate multiplier in the settings.

### It won't download my Reddit videos!
Try removing the question mark (?) and anything after it in the URL.

### I have a problem that isn't listed!
Please open a GitHub issue so that I can solve it.