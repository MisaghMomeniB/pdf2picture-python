# PDF to Picture Converter

A Python desktop utility that renders PDF pages into individual image files using pdf2image and Tkinter.

## Features
- PDF and destination folder selection through file dialogs.
- PNG, JPEG, BMP and TIFF output.
- Rendering at 300 DPI.
- Page-by-page progress and success/error dialogs.

## Requirements

Python 3 with Tkinter, pdf2image, Pillow and Poppler utilities available on PATH.

```bash
# Ubuntu / Debian
sudo apt install python3-tk poppler-utils
git clone https://github.com/MisaghMomeniB/pdf2picture-python.git
cd pdf2picture-python
python3 -m venv .venv
source .venv/bin/activate
pip install pdf2image Pillow
python src/source_code.py
```

On Windows, install Poppler separately and add its binary directory to PATH.

## Usage

1. Select the input PDF.
2. Select an existing writable output directory.
3. Choose an image format and click Convert to Images.

A three-page PDF exported as PNG produces page_1.png, page_2.png and page_3.png.

## Implementation

[src/source_code.py](src/source_code.py) contains the GUI, input validation, Poppler-backed conversion and output handling.

## Limitations

Pages are rendered into memory before saving, so large PDFs may consume substantial RAM. Existing files with the same generated names may be overwritten. Use a fresh output directory. Password-protected or malformed documents may fail.

## Contributing

Report conversion issues with the input format, operating system and error message. See [LICENSE](LICENSE).
