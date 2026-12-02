# mplayer
- install it with: `sudo apt-get install mplayer`
- there is a possibility to watch videos in the terminal using live ASCII-Art
- `mplayer -vo caca movie_name.mp4`   		# colored ASCII video
  `mplayer -vo aa -monitorpixelaspect 0.5 video_name.mp4`

# vlc
- see some information on vlc with: `vlc --longhelp --advanced | less`

# mpv
- `mpv --vid=1 <LINK>`

# xterm
- explanation: https://unix.stackexchange.com/questions/160212/watch-youtube-videos-in-terminal
- `xterm -fn 5x7 -geometry 250x80 -e "mplayer -vo aa:driver=curses <video-name.mp4>"`
- `youtube-dl <link> -o - | mplayer -cache 32767 -vo aa:driver=curses -`
- `youtube-dl <link> -o - | CACA_DRIVER=ncurses mplayer -cache 64000 -vo caca -`
