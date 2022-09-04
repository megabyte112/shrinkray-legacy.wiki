### FFMPEG can't be found!
Check that FFMPEG's "bin" folder contains 'ffmpeg' and 'ffprobe'. Run through the steps of adding to your system PATH again, you may need to restart your PC.

### I can give a video, but it doesn't work!
Open an issue and include the 'shrinkray.log' from shrinkray's "logs" folder. I'll be happy to figure it out.

### It didn't shrink my video small enough!
This sometimes happens, and I have no idea why - but it seems to be a limitation of FFMPEG or the video codec, not shrinkray. It usually happens with longer videos being compressed to very small sizes. You are able to edit the default target size as a setting within the .py file, and you can let shrinkray ask you for a target file size on every launch. If you're consistently getting too large videos, try decreasing the bitrate multiplier in the settings.

### It won't download my Reddit videos!
Try removing the question mark (?) and anything after it in the URL.

### I have a problem that isn't listed!
Please open a GitHub issue so that I can solve it.