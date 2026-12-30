# HP Prime PDF Viewer: send PDFs and images to your calculator

Convert PDFs and images into an HP Prime app with zoom and pan, and send it over USB. Your files are processed on your own computer.

## Single file (works offline)

1. Download [`hp-prime-pdf.html`](hp-prime-pdf.html) (open the file on GitHub and click **Download raw file**).
2. Double-click it to open it in Chrome, Edge or another Chromium-based browser.
3. Plug in the calculator and click **Connect HP Prime**.
4. Choose your PDF or images, adjust the options and click **Convert and send**.
5. Open the new app on the Prime. Press **Help** there to see the controls.

Nothing to install or compile. On Windows, close HP Connectivity Kit first. On Linux, your user may need permission to access the USB HID device.

## Website

The full WebTILP page, with the same converter: https://joaovg0111.github.io/hp-prime-pdf/webtilp.html

## Compatibility

Made specifically for the calculator with USB ID `03f0:1541` (HP, Inc Prime [G8X92AA]). The single file also accepts `03f0:0441`, untested. The Prime G2 is not supported by the single file.

The single file has been confirmed to send apps on Linux. Windows has not been tested.

If yours doesn't work, [open an issue](../../issues) with your USB ID, system, browser and the text in the Log, and it can be investigated. Remove your serial number from screenshots.

## Credits and license

Built on [WebTILP by Adriweb](https://github.com/adriweb/tilibs/tree/exp2-full-emscripten) and [tilibs/libhpcalcs](https://github.com/debrouxl/tilibs), under the GPL (see the license files in this repository). The single file includes [pdf.js](https://github.com/mozilla/pdf.js) (Apache-2.0). This is an independent project, not affiliated with HP or Texas Instruments.
