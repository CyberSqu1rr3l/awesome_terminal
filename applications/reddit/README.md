# rtv

installation:
```
sudo apt install python3-pip (or apk add py3-pip in alpine linux)
sudo pip install rtv
```
usage:
```
rtv [-s <subreddit_name>]
[1] hot 	[2] top 	[3] rising 	[4] new 	[5] controversial 	[6] glided
```
- use `/<subreddit_name>` to open a new subreddit in rtv
- `rtv --help` displays additional information on the usage of rtv
- press the space-bar to expand/collapse comments
- press l to view the full comment or post in less and h to move one window back
- q and then y or just Q to exit rtv

configuration:
- the search history is located in `~/.local/share/rtv/history.log`

themes:
- use the F2 and F3 keys inside rtv to cycle through all the already installed themes
- list all installed themes with: `rtv --list-themes` and select one with `--theme`

# reddio
