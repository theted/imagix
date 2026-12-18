# Imagix

Simple image manipulation using Python, ImageMagick & HTMX.

![Imagix in the browser: an image with a wide white border has been uploaded, and the cropped result is shown below the form](docs/screenshot.webp)

## Requirements

- Python ~3.11

## Installation

```bash
source bin/activate
```

## Usage

```bash
python3 server.py
```

## Docker

```bash
docker build -t imagix .
docker run -p 5000:5000 imagix
```
