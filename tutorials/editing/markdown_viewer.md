# grip
- install grip with: `sudo apt install grip`
- render the file example.md: `grip -b example.md`

# pandoc
- convert README.md files to a PDF: `sudo apt install pandoc`
- `pandoc README.md -o README.pdf`
- `pandoc --from=gfm --to=pdf -o README.pdf README.md` (GitHub flavored)
- `sed -se '\\newpage' README.md | pandoc README.md -o README.pdf`
