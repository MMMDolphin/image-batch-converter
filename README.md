# Image Batch Converter

Converts every image in a folder to one format (WebP, PNG, JPEG and others) in a single run, locally, with no upload and no daily limits of online converters. We use it to prepare images for fast websites.

Built by [Saitami.bg](https://saitami.bg), a software company in Sofia, Bulgaria.

## Run it

Python 3 with Pillow:

```bash
pip install Pillow
python main.py
```

The script asks for the input folder, the output folder and the target format, detects the format of each file and writes the converted copies to the output folder. Supported: JPEG, PNG, BMP, GIF, TIFF, ICO, WEBP.
