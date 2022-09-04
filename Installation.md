Firstly, install Python either from [their website](https://www.python.org/downloads/), or the [Microsoft Store](https://apps.microsoft.com/store/detail/python-39/9P7QFQMJRFP7).

Now you will need to install [FFMPEG](https://ffmpeg.org/download.html).

FFMPEG's "bin" folder will need to be added to your system PATH. Here's a brief tutorial on how to do this on Windows:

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

### 6) Choose "Ok" on all windows.

You can now download the latest shrinkray.py from the [Releases](https://github.com/megabyte112/shrinkray/releases) page, and run it.

# First Launch

The first time shrinkray is launched, you will likely need to install dependencies. shrinkray will do this automatically for you using Python's built in "pip" package manager. You may see some warnings or errors during installation, but if you see "Installation complete!", you can assume everything is good.

You will also be warned if FFMPEG isn't detected.