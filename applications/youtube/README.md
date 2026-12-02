# ytfzf

# youtube-dl

- this command line tool makes it possible to easily download YouTube videos from the terminal and it allows downloading them in several available video or audio formats such as .opus, .mp4 etc., moreover one can choose the quality of the video that shall be downloaded
- installation: `sudo apt install youtube-dl` and update it with `youtube-dl -U`
- to download a youtube video, use `youtube-dl <video_url>`
- since the new confirmation page in youtube, one has to use a special cookie header
  to download these videos: `youtube-dl --add-header 'Cookie:' <video_url>`
- if you want to download only the audio from the video, use `youtube-dl -x` and you may specify the format of the audio file with `youtube-dl -x --audio-format mp3`
- `youtube-dl -x --add-header 'Cookie:'` to download only the audio file of a video from YouTube
- use `youtube-dl -f "bestvideo[height>=720]+bestaudio/best" -ciw -o "%(title)s.%(ext)s" -v <url-of-channel>` to download an entire channel

# mps-youtube

https://github.com/mps-youtube/mps-youtube

# ytsm

https://github.com/chibicitiberiu/ytsm

# yt-dlp config

https://github.com/dmn001/youtube_channel_archiver
