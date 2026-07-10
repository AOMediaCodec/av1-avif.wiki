This page gathers some known implementations supporting AVIF, and provides some test files.

# Implementations

## Reference software
AOM maintains a reference implementation for producing and reading AVIF files: [libavif](https://github.com/AOMediaCodec/libavif). It is a lightweight library for processing AVIF images, and includes some sample applications. It has plugins for a number of commonly used AV1 codec implementations and can be used for encoding/decoding AVIF images.

## Muxers
- MP4Box from the [GPAC Project](http://gpac.io) can [create HEIF files](https://gpac.wp.imt.fr/2017/06/09/gpac-support-for-heif/) and in particular AVIF files with Image Items from the Key Frames of an AV1 video stream, with the following command-line: 
`MP4Box -add-image file.av1:time=0 -brand avif file.avif`.
- [Colorist](https://joedrago.github.io/colorist/) allows you to generate synthetic AVIF files (color bars, color gradients, transparency, ...) or to convert existing files, taking into account various HDR parameters (luminance, color profiles ...). It is based on [libavif](https://github.com/AOMediaCodec/libavif) for the AVIF muxing and on libaom for the encoding.
- [go-avif](https://github.com/Kagami/go-avif) is an AVIF encoder for Go using libaom.
- [cavif](https://github.com/link-u/cavif) is an AVIF encoder, using libaom directly.
- [libheif](https://github.com/strukturag/libheif) contains a HEIF and AVIF encoder, using libaom or rav1e for AVIF encoding.
- [CrabbyAvif](https://github.com/webmproject/CrabbyAvif) contains an AVIF encoder, using libaom for AVIF encoding. It is written in Rust for memory safety and provides a C API compatible with [libavif](https://github.com/aomediacodec/libavif).

## Demuxers / Players
- Browser support can be verified at [caniuse.com](https://caniuse.com/?search=avif)
- MP4Box.js is a demuxer for ISOBMFF file with support for AVIF files. You can for example [inspect](https://gpac.github.io/mp4box.js/test/filereader.html) the content of an AVIF file
- This [player](https://cconcolato.github.io/wasm-av1/) allows you to visualize AVIF files (only one image item at the moment). It is based on the [WASM compilation of Libaom](https://github.com/GoogleChromeLabs/wasm-av1).
- Windows File Explorer can show AVIF thumbnails, display Exif metadata and preview AVIF images. Requires the Windows 10 May 2019 Update, and the [AV1 Video Extension](https://www.microsoft.com/en-us/p/av1-video-extension-beta/9mvzqvxjbq9v).
- MSPaint.exe. The "Paint" app in Windows 10 can display AVIF images. Requires the Windows 10 May 2019 Update and the [AV1 Video Extension](https://www.microsoft.com/en-us/p/av1-video-extension-beta/9mvzqvxjbq9v).
- WMPlayer.exe. Windows Media Player in Windows 10 can display AVIF images. Requires the Windows 10 May 2019 Update and the [AV1 Video Extension](https://www.microsoft.com/en-us/p/av1-video-extension-beta/9mvzqvxjbq9v).
- [avif.js](https://github.com/Kagami/avif.js) polyfill adds support for displaying AVIF in a browser.
Requires workable AV1 in `<video>` tag.
- [Nightly VLC](https://nightlies.videolan.org/) is able to display both AVIF and AVIS files.
- [davif](https://github.com/link-u/davif) is an AVIF decoder, using dav1d directly.
- [libheif](https://github.com/strukturag/libheif) contains a HEIF and AVIF decoder, using libaom for AVIF decoding.
- [CrabbyAvif](https://github.com/webmproject/CrabbyAvif) contains an AVIF decoder, using dav1d or [Android MediaCodec](https://developer.android.com/reference/android/media/MediaCodec) for AVIF decoding. It is written in Rust for memory safety and provides a C API compatible with [libavif](https://github.com/aomediacodec/libavif).

## Editors
- [libgd](https://github.com/libgd/libgd/releases/tag/gd-2.3.2) is an open source code library for the dynamic creation of images by programmers, including AVIF.
- Windows File Explorer can edit the "Date Taken", "Copyright" and a few other metadata fields in AVIF files. (To edit these fields, right-click on the file, and then choose "Properties" and "Details".) This requires the Windows 10 May 2019 Update and the [AV1 Video Extension](https://www.microsoft.com/en-us/p/av1-video-extension-beta/9mvzqvxjbq9v).
- Windows File Explorer can rotate AVIF files. (To do this, right-click on the file and choose "Rotate left" or "Rotate right".) This requires the Windows 10 May 2019 Update and the [AV1 Video Extension](https://www.microsoft.com/en-us/p/av1-video-extension-beta/9mvzqvxjbq9v).

## Windows 10 programming APIs
- [Windows Imaging Component (WIC)](https://docs.microsoft.com/en-us/windows/desktop/wic/-wic-about-windows-imaging-codec). This API supports AVIF when the [AV1 Video Extension](https://www.microsoft.com/en-us/p/av1-video-extension-beta/9mvzqvxjbq9v) is installed. (Requires the Windows 10 May 2019 Update.) The API is recommended for Windows apps written in C++.
- [Windows.Graphics.Imaging](https://docs.microsoft.com/en-us/uwp/api/windows.graphics.imaging). This API supports AVIF when the [AV1 Video Extension](https://www.microsoft.com/en-us/p/av1-video-extension-beta/9mvzqvxjbq9v) is installed. (Requires the Windows 10 May 2019 Update.) The API is recommended for Windows apps written in C# or JavaScript and also works with C++. An overview of how to use the API is available [here](https://docs.microsoft.com/en-us/windows/uwp/audio-video-camera/imaging), and there is a [complete sample app](https://github.com/Microsoft/Windows-universal-samples/tree/master/Samples/SimpleImaging) on GitHub.

## Apple platforms programming APIs
The [Image I/O](https://developer.apple.com/documentation/imageio) framework on Apple platforms has support for decoding AVIF files.

## See Also

- AVIF support documentation on [Wikipedia](https://en.wikipedia.org/wiki/AVIF#Support).

# Example files
- [Netflix AVIF files](http://download.opencontent.netflix.com/?prefix=AV1/Chimera/AVIF/)
- [Microsoft AVIF files](https://github.com/AOMediaCodec/av1-avif/tree/master/testFiles/Microsoft)
- [Link-U AVIF files](https://github.com/AOMediaCodec/av1-avif/tree/master/testFiles/Link-U)
