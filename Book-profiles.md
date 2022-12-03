Using book profiles targetting a specific device ensures EPUBs have a fixed layout and can fill the entire screen (no white bars).

## Kobo
Kobo devices support CBZ, so that's the default format. Use `--epub` to create a Kobo KEPUB.

### Models:

- **KOF** - Kobo Forma/Sage

- **KOL** - Kobo Libra 1/2

- **KOE** - Kobo Elipsa/Aura One

- **KOC** - Kobo Clara HD/2E

- **KON** - Kobo Nia


## Kindle
Kindle devices are much more restrictive with ebook formats, so EPUB is the default. Use `--cbz` to force CBZ.

Also, Amazon uses a bullshit proprietary format internally, so you can't directly sideload your comics, you need to use the ["Send to Kindle" service](https://www.amazon.com/sendtokindle).

### Models:

- **PW5** - 6.8" Kindle Paperwhite (11th gen)

- **PW3** - 6" Kindle Paperwhite (7-10th gen)/Basic (10th gen)

- **PW2** - 6" Kindle Paperwhite (5-6th gen)

- **KT2** - Kindle Basic (7-8th gen)

- **KOA** - Kindle Oasis

- **KVO** - Kindle Voyage

Kindle model numbers can be a bit cryptic, please refer to this helpful [article](https://www.androidauthority.com/which-kindle-model-do-i-have-1073996/) if you can't figure out which model you have.

If your device isn't listed here feel free to create an issue!

## Examples

Create an fixed-layout EPUB for a Kobo Forma:

    recbz --epub -p KOF file.cbz

Create a fixed-layout EPUB for a 2022 Kindle Paperwhite:

    recbz -p PW5 file.cbz
