# wikit

Area of Application
-------------------
This command line program retrieves Wikipedia summaries for a keyword.

Usage
-----
```
$ wikit <search_query>

$ wikit <search_query> -a | less # display all sections of the article page
$ wikit <search_query> -b        # open the full article in the default browser
$ wikit <search_query> -l pt     # specify a language code (e.g. pt, ja, de)
$ wikit <search_query> --link    # print a link to the full article in the end
$ wikit <search_query> --line    # set the line wrap length to a following num
```
Installation
------------
```
$ sudo apt-get install nodejs (or sudo apk add nodejs)
$ sudo apt-get install npm (or sudo apk add npm)
$ sudo npm install wikit -g
```
Links
-----
[github] https://github.com/KorySchneider/wikit
[language codes] https://www.w3schools.com/tags/ref_language_codes.asp
