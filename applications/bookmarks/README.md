# buku

Area of Application
-------------------
This tool is a customizable bookmark management utility in the terminal.

Usage
-----
To add a bookmark, use `buku -a "<html_link> tag1, tag2, ..."` with the tags.
The `buku --update` command fetches all the bookmark titles from the web again.
With `buku -p` it is possible to get a listing of all bookmarks in the database.

The command `buku -w <number>` opens a file in which the bookmarks with its
associate tags can be edited. This requires the $EDITOR environment variable
to specified with, for example `export EDITOR="vi"` in the ~/.bashrc script.

In order, to get more usage information, either use `man buku` or in the inter-
active menu `[buku (? for help)] ?` which is less extensive.

Synchronization
---------------
In order to synchronize the `buku` database, simply move it to the synchronized
folder and create a symbolic link in the configuration folder for `buku` with.
```
$ mv ~/.local/share/buku/bookmarks.db ~/Dropbox/Public/bookmarks.db
$ ln -s ~/Dropbox/Public/bookmarks.db ~/.local/share/buku/bookmarks.db
```
Import and Export
-----------------
Export the bookmarks with the command `buku -e bookmarks.html` and import them
from a file with `buku -i bookmarks.html`. Since the bookmarks are then saved
in a folder called "buku bookmarks", we may want to remove this automatically
recognized tag with the command `buku --replace "buku bookmarks"`.

Encryption
----------
To encrypt the bookmarks database with an AES256 algorithm, use the command
`buku --lock` followed by a password and `buku --unlock` to decrypt it.

Expandability
-------------
Encrypting the bookmarks database may provide useful, especially if we don't
trust the synchronization channel. In order, to make this feasible we need a
built-up script that encrypts the database by default and decrypts it only
upon reading from the file or modifying bookmark entries. The idea would be,
to either manually enter a password every time or storing a key file on the
system if it can be trusted and the synchronization is the critical part.

Installation
------------
```
$ python3 --version                                      # at least version 3.3
$ sudo apt-get install python3-cryptography python3-bs4  # install dependencies
$ cd /tmp
$ git clone https://github.com/jarun/Buku.git
$ cd Buku
$ sudo make install
$ cd auto-completion/bash/
$ sudo cp buku-completion.bash /etc/bash_completion.dpython3 --version
```
Troubleshooting
---------------
Installing on Termux follows a different package installation approach:
```
$ export CARGO_BUILD_TARGET=aarch64-linux-android
$ pkg install binutils
$ pip install certifi
$ pip3 install buku
```
In order to open links, from Termux in the browser of our choice use:
```
$ pkg install termux-api
$ echo "export BROWSER='termux-open-url'" > ~/.bashrc; source ~/.bashrc
```
Links
-----
[github] https://github.com/jarun/buku
[article] https://itsfoss.com/buku-command-line-bookmark-manager-linux/
[wiki entries] https://github.com/jarun/buku/wiki
[termux] https://rachmadaniharyono.github.io/Buku/wiki/Installation-on-Termux.html
[pypi project] https://pypi.org/project/buku/
[synchronization] https://github.com/jarun/Buku/wiki/System-integration#sync-bookmarks-with-a-web-service
