# rfcv

Area of Application
-------------------
This tool prints RFC texts in plain text with color coding in the terminal with
`less` after downloading it with `curl` and saving it under: ~/.local/share/rfc/

Expandability
-------------
Any previously downloaded RFC (i.e. Request For Comments) texts in the storage
location can be accessed without internet access. So, a web scraper that goes
through all RFC numbers and downloads them could provide useful if we plan on
working offline and still want to potentially access RFC details on demand.

Usage
-----
```
$ rfcv <number>
```
Installation
------------
```
$ python3 -m pip install requests
$ curl -sL https://raw.github.com/amakukha/rfcv/master/rfc_color.py > ~/.local/bin/rfc_color.py
$ curl -sL https://raw.github.com/amakukha/rfcv/master/rfcv > ~/.local/bin/rfcv
$ chmod u+x ~/.local/bin/rfcv
```
Troubleshooting
---------------
Make sure to update the contents of the `rfcv` script to reference the correct
file path to the `rfc_color.py` base script.

Links
-----
[github] https://github.com/amakukha/rfcv
