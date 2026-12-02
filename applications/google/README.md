installation:
- `sudo curl -sL "https://raw.githubusercontent.com/Bugswriter/tuxi/main/tuxi" -o /usr/local/bin/tuxi`
- `sudo chmod +x /usr/local/bin/tuxi`

you may need to install the requirements for tuxi:
- pup: `go get github.com/ericchiang/pup (install go with sudo apt install golang-go)`
- recode: `sudo git clone https://github.com/rrthomas/recode.git`, after installing all the gnu 4 
  components, you can execute these scripts: `sudo ./bootstrap` and `sudo ./configure`
  and after that you can check and install recode with: `make check && make install`
- jq: install jq after entering the name and then you get prompted to enter y or n

# googler
https://itsfoss.com/review-googler-linux/
