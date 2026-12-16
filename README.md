# SigMF meta builder

App that turns one Excel workbook into RFix-style `.sigmf-meta` files, one per IQ recording.

This repository contains only the programs. Workbooks are read on your computer and are not uploaded anywhere. Nothing else needs to be installed.

## Windows

[sigmf-meta-builder-windows.exe](sigmf-meta-builder-windows.exe) reads the HTC, Cellular Protocol, and 2G Frequencies sheets from one workbook, and it applies every HTC row to every recording in that file. Double-click it. Windows may ask you to keep the file because it was downloaded from the internet. Your browser opens the app at http://127.0.0.1:4317. If that port is busy, the app picks the next free port. Close the console window when you are finished.

It reads `.wav` and `.sigmf-data` files in the chosen folder and in folders inside it. A new recording is written as little-endian `ci16_le`. An existing little-endian `.sigmf-data` file is kept; a big-endian file is converted in place. The sample center is stored in the meta file, and annotation edges are absolute frequencies around their original centers. A 2G detection needs energy at least 180 kHz wide. A channel beside another 2G is still detected.

## Mac

These programs are the same app. Apple silicon MacBooks (M1 or newer) use [sigmf-meta-builder-mac](sigmf-meta-builder-mac). Older Intel MacBooks use [sigmf-meta-builder-mac-intel](sigmf-meta-builder-mac-intel). To see which one you have, open Apple menu → About This Mac. Chip says Apple M1, M2, M3, or M4 for the first file, and Intel for the second.

1. Download the file that matches the Mac.
2. Open Terminal, go to the download folder, and allow it to run:

```bash
cd ~/Downloads
chmod +x sigmf-meta-builder-mac
xattr -d com.apple.quarantine sigmf-meta-builder-mac
./sigmf-meta-builder-mac
```

Use `sigmf-meta-builder-mac-intel` in those commands instead if that is the file you downloaded.

3. Your browser opens the app at http://127.0.0.1:4317. If that port is busy, the app picks the next free port.
4. Press Control+C in the Terminal window when you are finished. That stops the app.

macOS may say the file is from an unidentified developer. The `xattr` command above clears the download block. If macOS still refuses, open System Settings → Privacy & Security and choose Open Anyway.

## Use

1. Load the workbook. It holds the **HTC** sheet, the **Cellular Protocol** sheet, and the **2G Frequencies** sheet.
2. Set the **recording folder**. The file names match the IQ Recording column, including files in subfolders. A row named `iq_….wav` also matches `iq_….sigmf-data`.
3. Every HTC row is applied to every recording. Direction can limit the run to UL, DL, or UL/DL.
4. Click **Create SigMF files**. The app writes a `.sigmf-meta` next to each recording: HTC annotations, including 2G cells, then 2G detections, then edges fitted to the measured signal. A `.wav` file also gets a new `.sigmf-data` file. An existing `.sigmf-data` file is kept; a big-endian file is converted to little-endian `ci16_le`.
5. Download one meta file, or download `sigmf-meta.zip`.

**Options** holds the IQ datatype (`ci16_le` unless the recordings use another format), and switches for 2G annotations and edge fitting. Annotation edges stay on the original center frequency. A fitted 2G box stays between 180 and 200 kHz.
