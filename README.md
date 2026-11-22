# Bar-Code Text Encoder & Decoder

A small Python project from an AI security course that hides text in an image as a pattern of vertical bars, then reads it back from the image alone.

![Example output](Output.png)

## How it works

**Encoding:** each letter becomes a black bar whose width encodes its position in the alphabet (A = 2 px, B = 3 px … Z = 27 px), separated by 9 px gaps. A space is drawn as a short 1 px bar. The result is saved as `Output.png`.

**Decoding:** the program scans one horizontal line across the middle of the image, measures the width of each run of black pixels, and converts each width back into a letter or a space.

## Limitations

- Supports the letters A–Z and spaces only; other characters are not encoded.
- There is no error correction, so a resized or compressed image will not decode correctly.

## Run it

```bash
pip install numpy pillow
jupyter notebook ass-3.ipynb
```

## Tech

Python · NumPy · Pillow
