# Scanning Documents
Use this cheat-sheet to scan physical documents directly from the terminal, configure scanning parameters, and convert scanned images into PDF documents.

> [!NOTE]
> Most examples use `scanimage`, a command-line scanning utility provided by *Scanner Access Now Easy* (SANE). Install the required utilities with `sudo apt install sane-utils simple-scan img2pdf`.

## Scanner Detection
### a. List available scanners
Detect and list all scanners accessible through SANE, including their device identifiers.
```sh
scanimage -L
```

### b. Display supported scanner options
Display the available scanning modes, resolutions, dimensions, and other device-specific options.
```sh
scanimage -d 'escl:http://localhost:60000' --help
```
> [!IMPORTANT]
> Supported scanning modes, resolutions, and dimensions depend on the scanner and its backend. Replace `escl:http://localhost:60000` with the device identifier returned by `scanimage -L`.

### c. Open the graphical scanning utility
Launch *Simple Scan*, a graphical utility that supports both color and grayscale scanning.
```sh
simple-scan
```

## Scanning Documents

### a. Scan a document at high resolution
Scan a document in color at 1200 DPI using the default scanning area and save the result as a TIFF image.
```sh
scanimage -d 'escl:http://localhost:60000' \
    --mode Color \
    --resolution 1200 \
    --format=tiff > document.tiff
```
> [!TIP]
> A resolution of 300 DPI is generally sufficient for text documents, while 600 DPI is recommended for detailed documents and 1200 DPI for high-resolution images. Higher resolutions increase scanning time and file size.

### b. Scan a document with custom dimensions
Specify the scanning area's top-left coordinates, width, and height in millimeters. Scan the selected area in color at 600 DPI and save the result as a TIFF image.
```sh
# Top-left coordinates: (0, 0) mm
# Width:  215.223 mm
# Height: 296.333 mm
scanimage -d 'escl:http://localhost:60000' \
    --mode Color \
    --resolution 600 \
    -l 0 -t 0 -x 215.223 -y 296.333 \
    --format=tiff > document.tiff
```

### c. Scan an A4 document
Set the scanning area to the standard A4 paper dimensions (210 × 297 mm) and scan the document in color at 300 DPI.
```sh
scanimage -d 'escl:http://localhost:60000' \
    --mode Color \
    --resolution 300 \
    -l 0 -t 0 -x 210 -y 297 \
    --format=tiff > document.tiff
```

### d. Scan a document in grayscale
Scan a document in grayscale instead of color to reduce file size while preserving shades of gray.
```sh
scanimage -d 'escl:http://localhost:60000' \
    --mode Gray \
    --resolution 300 \
    --format=tiff > document.tiff
```

## Converting Documents
### a. Convert a TIFF image to PDF
Convert a scanned TIFF image into a PDF document without reducing its image quality.
```sh
img2pdf document.tiff -o document.pdf
```

### b. Convert multiple TIFF images to a single PDF
Combine multiple scanned images into a single multi-page PDF document. The pages appear in the order in which the input files are specified.
```sh
img2pdf page-01.tiff page-02.tiff page-03.tiff -o document.pdf
```

### c. Scan a document directly to PDF
Pipe the scanned TIFF image directly into `img2pdf` without creating an intermediate image file.
```sh
scanimage -d 'escl:http://localhost:60000' \
    --mode Color \
    --resolution 600 \
    --format=tiff | img2pdf -o document.pdf
```

> [!IMPORTANT]
> Converting scanned images to PDF does not automatically make the document searchable or its text selectable. *Optical Character Recognition* (OCR) is required to add a searchable text layer.

## Scanner Parameter Reference

| Parameter          | Description                              | Example                       |
|--------------------|------------------------------------------|-------------------------------|
| `-L`               | List available scanners                  | `scanimage -L`                |
| `-d`               | Specify the scanner device               | `escl:http://localhost:60000` |
| `--help`           | Display supported options                | `--help`                      |
| `--mode`           | Specify the scanning mode                | `Color`, `Gray`, `Lineart`    |
| `--resolution`     | Specify the resolution in DPI            | `300`, `600`, `1200`          |
| `-l`               | Left offset in millimeters               | `0`                           |
| `-t`               | Top offset in millimeters                | `0`                           |
| `-x`               | Width of the scanning area in mm         | `210`                         |
| `-y`               | Height of the scanning area in mm        | `297`                         |
| `--format`         | Specify the output image format          | `tiff`, `png`, `jpeg`, `pnm`  |

## Paper Size Reference

| Paper Size | Width (mm) | Height (mm) |
|------------|-----------:|------------:|
| A3         | 297        | 420         |
| A4         | 210        | 297         |
| A5         | 148        | 210         |
| A6         | 105        | 148         |
| US Letter  | 215.9      | 279.4       |
| US Legal   | 215.9      | 355.6       |

## Scanning Resolution Reference

| Resolution | Recommended Use                          |
|-----------:|------------------------------------------|
| 150 DPI    | Drafts and low-resolution previews       |
| 300 DPI    | Standard text documents and OCR          |
| 600 DPI    | Detailed documents and illustrations     |
| 1200 DPI   | High-resolution photographs              |

> [!NOTE]
> *Dots Per Inch* (DPI) determines the scanning resolution. Doubling the resolution quadruples the number of pixels for the same scanning area.
