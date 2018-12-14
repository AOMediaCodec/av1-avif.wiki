This page gathers some known implementations supporting AVIF, and provides some test files.

# Implementations

## Muxers
- MP4Box from the [GPAC Project](http://gpac.io) can [create HEIF files](https://gpac.wp.imt.fr/2017/06/09/gpac-support-for-heif/) and in particular AVIF files with Image Items from the Key Frames of an AV1 video stream, with the following command-line: `MP4Box -add-image file.av1:time=0 -ab avif file.avif`.

## Demuxers / Players
- MP4Box.js is a demuxer for ISOBMFF file with support for AVIF files. You can for example [inspect](https://gpac.github.io/mp4box.js/test/filereader.html) the content of an AVIF file
- This [player](https://cconcolato.github.io/wasm-av1/) allows you to visualize AVIF files (only one image item at the moment). It is based on the [WASM compilation of Libaom](https://github.com/GoogleChromeLabs/wasm-av1).
- [Microsoft packs info to be added]

# Example files
[Links to follow]