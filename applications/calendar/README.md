# khal

Area of Application
-------------------
This tool is a customizable and synchronizable calendar viewer for the terminal.

Synchronization
---------------
```
~/.config/khal$ ln -s ~/Syncthing/Configuration/khal/config .
~/.config/khal$ ln -s /sdcard/Syncthing/Configuration/khal/mobile config
```
Expandability
-------------
Right now, every time we perform changes on the configuration file, we need to
copy this file to the mobile configuration file. The reason for this, is that
the calendar files are located not in the home directory but under "/sdcard".
How can we automate this process by introducing a path variable that can be
set with differing file systems on computers and mobile devices?

Usage
-----
Public holidays are by default no included in `khal` so we manually search for
a ".ics" holiday file of our home country and then import the dates to `khal`.
To automatically add all entries from the [de public holidays] file without a
prompt confirmation, use the "--batch" flag as follows.
`$ khal import Feiertage\ Deutschland.ics -a public-holidays --batch`

Installation
------------
```
$ sudo apt-get install khal
```
On Termux, install a few requirements and then use pip to install khal:
```
$ pkg update && pkg upgrade
$ pkg install python git libxml2 libxslt
$ pip install khal
```
Links
-----
[github] https://github.com/pimutils/khal
[khal docs] https://khal.readthedocs.io/en/latest/index.html
[de public holidays] https://www.feiertage-deutschland.de/kalender-download/
