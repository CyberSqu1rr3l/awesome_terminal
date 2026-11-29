# cmus

installation: `sudo apt install cmus`

menu:
```
1    view a tree with all the added artists and albums sorted
2    view a sorted view of all the songs in the cmus library
3    view all the playlists created in cmus
4    toggle the view queue, i.e. all the songs that will be played next if specified
5    view the browser, i.e. file directory tree to search some music that shall be added
6    view the filters for the genre and file extensions
7    toggle settings and the manual usage for cmus, there are some options one can change
```
common usage options:
```
c  pause the player
b  play the next song in the player
z  play the previous song in the player
s  shuffle the following songs in the player
i  toggle show hidden files
```
modify playlists:
- `:pl-create <new-playlist-name>` adds a playlist with the given name
- adds songs to a playlist by selecting it with SPACE in the 3 MENU and then use
  `:add /path/to/music` to add all the songs contained in the directory tree followed by the path
- in order to rename a playlist, first select it in the 3 MENU with SPACE and then use
  `:pl-rename <new-playlist-name>`
- delete a playlist by selecting it with SPACE and then pressing D

# moc
