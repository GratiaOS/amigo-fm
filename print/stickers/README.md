# Amigo FM stickers: A4, 8 × 90 × 50 mm

A sheet of eight stickers (trim 90 × 50 mm, bleed 2 mm, crop marks) with a QR code to the guest door,
<https://firegate.space/guest>, in the corner the artwork leaves free.

- `artwork.png`: the picture, 2000 × 1116, 16:9, covers the trim with bleed and no distortion.
- `qr.svg`: the QR code as a vector, error correction H (30%), made from the exact address.
- `print.html`: the sheet. The address in its footer is only a label; the code is `qr.svg`.

Make the code again (if the address changes, only this file changes):

```bash
npx qrcode -t svg -e H -d 111111 -l F4EAD5 -o qr.svg "https://firegate.space/guest"
```

(`-d` and `-l` are the dark and light colours; `-m` in this tool is the mask, not the margin.)

Export the PDF at 100%: open `print.html` in Chrome, Print, paper A4, margins None, scale 100%, background graphics on,
save as `amigo-fm-a4.pdf` (not kept in the repository: it is made from these files).

Check the exported PDF, not the source: it must decode eight times to the address.

```bash
brew install poppler zbar
pdftoppm -png -r 300 -singlefile amigo-fm-a4.pdf page
zbarimg --raw -q page.png | sort | uniq -c    # expect: 8 https://firegate.space/guest
```
