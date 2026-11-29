# castero

installation: `pip3 install castero`
- by default, it can be found in the `~/.local/bin folder`, where it can be executed with `./castero`
- add the `~/.local/bin` folder to the PATH variable with `export PATH="~/.local/bin:$PATH"`
- now, castero can be executed with the castero command

import podcasts:
- castero supports importing and exporting an OPML file of my subscriptions
- view castero --help for some additional notes on how this works
- castero --import podcast-subscriptions.opml feed the content of the file to add

commands in castero:
```
h           - show this help screen
q           - exit the client
a           - add a feed
d           - delete the selected feed
r           - reload/refresh feeds
s           - save episode for offline playback
UP/DOWN     - navigate up/down in menus
RIGHT/LEFT  - navigate right/left in menus
PPAGE/NPAGE - scroll up/down in menus
ENTER       - play selected feed/episode
SPACE       - add selected feed/episode to queue
c           - clear the queue
n           - go to the next episode in the queue
i           - invert the order of the menu
/           - filter the contents of the menu
m           - mark episode as played/unplayed
p or k      - pause/play the current episode
f or l      - seek forward
b or j      - seek backward
=/-         - increase/decrease volume
]/[         - increase/decrease playback speed
u           - show episode URL
1-4         - change between client layouts
```
# podcast-cli

installation:
- `sudo wget https://github.com/goulinkh/podcast-cli/releases/download/1.3.1/podcast-cli-1.3.1-linux-amd64 -O /usr/local/bin/podcast-cli`
- `sudo chmod +x /usr/local/bin/podcast-cli`
