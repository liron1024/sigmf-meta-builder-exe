# SigMF meta builder

App that turns two Excel workbooks into RFix-style `.sigmf-meta` files, one per IQ recording.

This repository contains only the programs. Workbooks are read on your computer and are not uploaded anywhere. Nothing else needs to be installed.

## Windows

Two programs. Double-click one. Windows may ask you to keep the file because it was downloaded from the internet. Your browser opens the app at http://127.0.0.1:4317. If that port is busy, the app picks the next free port. Close the console window when you are finished.

- [sigmf-meta-builder.exe](sigmf-meta-builder.exe) takes three workbooks: BTS Hunter, the Cellular protocol, and the 2G frequencies.
- [unified_excel_exe.exe](unified_excel_exe.exe) takes one workbook. It reads the HTC, Cellular Protocol, and 2G Frequencies sheets, and it applies every HTC row to every recording in that file.

Both programs find WAV files in the chosen folder and in any folder inside it, and fit annotation edges to the measured carrier.

## Mac

These programs take the same three workbooks as `sigmf-meta-builder.exe`, and they fit annotation edges to the measured carrier. Apple silicon MacBooks (M1 or newer) use [sigmf-meta-builder-mac](sigmf-meta-builder-mac). Older Intel MacBooks use [sigmf-meta-builder-mac-intel](sigmf-meta-builder-mac-intel). To see which one you have, open Apple menu → About This Mac. Chip says Apple M1, M2, M3, or M4 for the first file, and Intel for the second.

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

1. Load the **BTS Hunter** workbook, the **Cellular protocol** workbook, and the **2G frequencies** workbook.
2. Set the **WAV folder**. The file names match the IQ Recording column, including files in subfolders. Browse opens a folder window, or paste the path.
3. Dates start from the days in the HTC file. Change them when you need a different set.
4. Click **Create SigMF files**. The app writes one `.sigmf-meta` for each WAV recording: HTC annotations, 2G annotations, then edges fitted to the measured signal. A progress bar shows the recording it is on.
5. Download one file, or download the WAV recordings’ files as `sigmf-meta.zip`.

**Options** holds the IQ datatype (`ci16_be` unless the recordings use another format), and switches for 2G annotations and edge fitting. **All recordings** shows every cellular row, the date filter, empty files, and the annotation detail.

A cell is written into a recording when one of its sightings is on that recording's day and its band overlaps the recording. Output names follow the IQ file name: `iq_…_0001.wav` becomes `iq_…_0001.sigmf-meta`.

`unified_excel_exe.exe` uses one workbook instead of the three files in step 1. Every HTC row in that workbook is used for every recording.
