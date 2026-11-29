
<img width="300" src="https://github.com/user-attachments/assets/3b101749-9125-4b90-add1-53e669f09f2c" />

# Silhoof Studio

<img width="700" src="https://github.com/user-attachments/assets/54a8273c-f489-432c-bb9f-d89a7ce68c62" />


An offline desktop workspace for designing, preparing and sending artwork to vinyl cutters and plotters. Import SVG, PNG, JPEG, etc. artwork, trace images, create text and shapes, and prepare cuts with dimensions in millimetres, and send to your machine. Artwork and project files stay on your computer; fonts are bundled for offline use.

This repository is the public download and information hub. The application source is maintained separately.

## Download Silhoof Studio 0.3.2

Installers are hosted by [Emerald Softlab](https://eslab.click/silhoof-studio).

| Platform | Download |
| --- | --- |
| macOS — Apple Silicon (M1 and later) | [Download DMG](https://eslab.click/downloads/Silhoof%20Studio-0.3.2-mac-arm64.dmg) |
| macOS — Intel | [Download DMG](https://eslab.click/downloads/Silhoof%20Studio-0.3.2-mac-x64.dmg) |
| Windows — x64 | [Download EXE installer](https://eslab.click/downloads/Silhoof%20Studio-0.3.2-win-x64.exe) |
| Linux — x64 | [Download AppImage](https://eslab.click/downloads/Silhoof%20Studio-0.3.2-linux-x86_64.AppImage) |

These are early, unsigned builds. macOS packages are not notarised. Windows and Linux packages were cross-built on macOS and have not been runtime- or hardware-tested on those systems.

## Install and get started

- **macOS:** Open the DMG and copy Silhoof Studio into Applications. Choose the build that matches your Mac. macOS may require approval in System Settings → Privacy & Security because the app is unsigned.
- **Windows:** Run the EXE installer and choose an installation location. Direct USB access requires a compatible libusb interface driver; the installer does not replace vendor drivers.
- **Linux:** Make the AppImage executable, then run it:

  ```sh
  chmod +x "Silhoof Studio-0.3.2-linux-x86_64.AppImage"
  "./Silhoof Studio-0.3.2-linux-x86_64.AppImage"
  ```

  A graphical desktop, FUSE2 support (or AppImage extraction), Electron's GTK/NSS dependencies and `libudev.so.1` are required. If USB access is denied, the package includes `60-silhoof-cutters.rules` for an administrator to install into `/etc/udev/rules.d/`, reload and reconnect the cutter.

Create a project, select the correct cutter profile and page size, then import or draw artwork. Check the cut preview and try a small material test before sending a full job. Close Silhouette Studio or CanvasWorkspace before connecting to a cutter from Silhoof.

## Features

- **Design at actual size:** Millimetre grid and rulers, snapping, exact positioning and scaling, rotation, alignment tools and measurement.
- **Import and trace:** SVG import plus PNG, JPEG, WebP, BMP and GIF reference images, with threshold and edge tracing.
- **Text and fonts:** Editable text with bundled DM Sans and Manrope fonts, plus custom TTF, OTF and WOFF fonts.
- **Edit vectors:** Node editing, simplify, weld, subtract, intersect, flip, eraser, stroke outlines and inward/outward offsets.
- **Organise artwork:** Groups, copy/paste, undo/redo, object visibility and independent cut toggles, plus a persistent local Favourites library.
- **Prepare cuts:** Material presets, force, speed, passes, blade/pen selection, blade compensation, overcut and heat-transfer-vinyl mirroring.
- **Keep projects local:** Autosave, `.silhoof` project files, SVG design export and GP-GL job export.
- **Preview and send:** Cut preview, command simulator and direct USB output for supported Graphtec/Silhouette profiles.
- **Brother output:** Actual-size ScanNCut FCM cut/draw export and experimental USB file transfer.

## Cutter compatibility

| Family | Current scope | Validation |
| --- | --- | --- |
| Graphtec Craft Robo CC200-20 | Direct USB cutting/plotting | Regular use confirmed on Apple Silicon macOS |
| Craft Robo CC300-20 and Silhouette SD | Direct USB profiles | Experimental; no physical testing in Silhoof |
| Silhouette Portrait 1–4 | Direct USB profiles | Experimental; no physical testing in Silhoof |
| Silhouette Cameo 1–5, Cameo 4 Plus/Pro, Cameo 5 Plus, Cameo Pro MK-II, Cameo 5 Alpha/Alpha Plus | Direct USB profiles | Experimental; no physical testing in Silhoof |
| Brother ScanNCut | FCM export for 12 × 12 and 12 × 24 inch mats; experimental cable transfer for USB identity `04F9:210F` | No Brother hardware validation; compatibility with every CM/SDX model is not established |

A profile does not establish full machine compatibility. Graphtec/Silhouette support currently targets a manual blade or pen in the primary holder, with no-mat / lined roll media. Modern models require a recognised ratchet blade or pen. Blade depth remains a manual setting.

AutoBlade adjustment, secondary holders, powered/rotary/kraft tools, Bluetooth, registration-mark print-and-cut, automatic tiling and Cricut direct control are not implemented. Curves are flattened into paths; editable Bézier handles are not available. SVG text and clones should be converted to paths before import, and clip/mask/filter effects resolved.

Brother cable transfer downloads a design to the machine; start cutting from the machine's own controls. Force, speed, passes and blade setup are set on the Brother machine.

The editor permits long pages, but each cutter profile enforces its own physical bounds. A longer page does not extend a cutter's working envelope.

**Stopping a job:** “Stop transmission” stops further host writes and monitoring; it cannot retract commands already buffered by the cutter. Use the machine's own stop/standby control to stop motion.

## Version 0.3.2

The CC200 USB sender now uses command-aligned batches of at most 512 bytes, with 64-byte writes and readiness checks between batches. The release includes the editor, Brother export/experimental transfer and all four platform packages listed above.

## Verify your download

Compare your downloaded file's SHA-256 checksum with the matching value below.

On macOS use `shasum -a 256 "filename"`; on Linux use `sha256sum "filename"`; on Windows PowerShell use `Get-FileHash "filename" -Algorithm SHA256`.

```text
7a9d168610be65bbcbbcc74268dc4e996de40d4643872e94ce3fe96960b8f6f4  Silhoof Studio-0.3.2-mac-arm64.dmg
73e8de2089e2517d5bbd27a80461492608b75a176f2517f8c85e1f7c0913753c  Silhoof Studio-0.3.2-mac-x64.dmg
fb9ccdbf1819366a26cb6e1182dc6b380cf0d0f352468453ac22348a8ce83c05  Silhoof Studio-0.3.2-linux-x86_64.AppImage
099274a11bc4125e51ddfeafa9a1710e128745cedc71a898d9428db92adb7d25  Silhoof Studio-0.3.2-win-x64.exe
```

## Feedback

Report problems through [GitHub Issues](https://github.com/ErinSteph/Silhoof-Studio/issues). Include the app version, operating system, cutter model and steps to reproduce the issue. For device issues, include whether discovery, connection or sending failed.

[Silhoof Studio website](https://eslab.click/silhoof-studio) · [Emerald Softlab](https://eslab.click)
