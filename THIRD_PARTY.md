# Third-Party Components

PTShot invokes unmodified external CLI tools as separate child processes and bundles open-source desktop and UI libraries for the portable Windows distribution.

## Component Summary

| Component | License | Project / Source |
| --- | --- | --- |
| Mosaic CLI 0.1.10 | MIT | https://github.com/mosaicvideo/mosaic/tree/v0.1.10 |
| oxipng 10.2.1 | MIT | https://github.com/oxipng/oxipng/tree/v10.2.1 |
| MediaInfo CLI / MediaInfoLib 26.10 | BSD-2-Clause (with component-specific notices) | https://mediaarea.net/en/MediaInfo/License · https://github.com/MediaArea/MediaInfo/tree/v26.10 |
| FFmpeg / ffprobe 9.0.2 (Gyan build) | GPL-3.0-or-later (linked libraries retain their own licenses) | https://www.gyan.dev/ffmpeg/builds/ · https://github.com/FFmpeg/FFmpeg/tree/946fcce07b |
| Python 3.14 | PSF License | https://www.python.org/downloads/source/ |
| Tcl / Tk 8.6 | Tcl/Tk License | https://www.tcl.tk/software/tcltk/license.html |
| PyInstaller bootloader 6.22.3 | GPL-2.0-or-later with bootloader exception | https://pyinstaller.org/en/stable/license.html |
| Electron 45.2.3 / Chromium | MIT / BSD and third-party notices | https://github.com/electron/electron/tree/v45.2.3 |
| M3 Expressive Web 1.8.0 | Apache-2.0 | https://github.com/kyra-labs/m3exp-web |
| Google Sans Flex | SIL OFL-1.1 | Bundled via `m3e-tokens`; full license retained |
| Material Symbols Rounded | Apache-2.0 | Bundled via `m3e-tokens`; full license retained |
| React 19.3.1 / React DOM | MIT | https://github.com/facebook/react |
| React Aria / React Stately / Motion | Apache-2.0 / MIT (per component notices) | See `THIRD_PARTY_LICENSES.txt` in the packaged build |

## License Files & Packaging Notes

- **External CLI tools**: Full upstream license notices are preserved in `tools/licenses/`. The bundled FFmpeg build's original `README.txt` documents its build configuration and linked libraries.
- **Python worker runtime**: The frozen Python worker's license notices are preserved under `resources/worker/_internal/`. The current Electron desktop package does not use Tcl/Tk.
- **Desktop shell & frontend**: Electron's license and Chromium third-party notices remain in the portable package root; `THIRD_PARTY_LICENSES.txt` aggregates npm package and font licenses.
- **Reproducible dependency pinning**: Automated tool downloads are pinned by URL and SHA-256 in `dependencies.lock.json`. When a pre-installed FFmpeg binary is reused during packaging, the build script records its exact version and SHA-256 hash in `BUNDLED_TOOLS.json` and copies its original license and README alongside it.
- **Remote services**: Pixhost is an external image-hosting service rather than a bundled library. Its API documentation is available at https://pixhost.to/api/index.html.
