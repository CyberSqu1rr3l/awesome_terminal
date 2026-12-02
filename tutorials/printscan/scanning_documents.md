```
$ scanimage -L
$ simple-scan               # GUI but only grey color as far as I know
$ scanimage -d 'escl:http://localhost:60000' --mode Color --resolution 1200 --format=tiff > document.tiff
$ scanimage -d 'escl:http://localhost:60000' --mode Color --resolution 600 -l 0 -t 0 -x 215.223 -y 296.333 --format=tiff > document.tiff
$ img2pdf document.tiff -o document.pdf
```
