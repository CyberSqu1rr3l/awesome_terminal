# translate-shell

Area of Application
-------------------
Translate shell is a command-line translator powered by Google Translate, Bing
Translator, Yandex Translate or Apertium.

Usage
-----
```
$ trans <word> | <website_url> | "<full_sentence>" | file://<path_to_the_file>

-b : brief mode to only display the translation and no explanation header

-s : provide the source language code or full name to translate from
-t : specify the target language with a code or the full name to translate to

-p : listen to the text-to-speech synthesis for the translation and original

-R : see a list of all available languages to translate and their codes
-L : view the details of the provided language(s) and some further links
```
Configuration
-------------
```
~/.config/translate-shell$ ln -s ~/Syncthing/Configuration/trans/init.trans .
```
Installation
------------
```
$ sudo apt-get install translate-shell
```
Update
------
1. Check for updates of the program with: `trans -U`
2. Download the new version: `wget http://www.soimort.org/translate-shell/trans`
3. Move the executable file: `chmod +x trans; sudo mv trans /usr/bin/; trans -U`

Links
-----
[github] https://github.com/soimort/translate-shell
[official website] https://www.soimort.org/translate-shell/
[blog article] https://ostechnix.com/use-google-translate-commandline-linux/
