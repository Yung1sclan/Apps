# Windows apps

Each folder opens an independent repository.

| App | What it does |
| --- | --- |
| [Flow](https://github.com/Yung1sclan/Flow) | Automate Windows tasks with triggers for apps, files, time and disk space. |
| [Mixdown](https://github.com/Yung1sclan/Mixdown) | Control per-app volume and save mixes for each Windows audio output. |
| [Relay](https://github.com/Yung1sclan/Relay) | Use a phone browser to control media and send text to a Windows PC over private Wi-Fi. |
| [Capture](https://github.com/Yung1sclan/Capture) | Capture, annotate and search screenshots with Windows OCR. |
| [SaveVault](https://github.com/Yung1sclan/SaveVault) | Back up game saves to versioned ZIP archives and restore earlier versions. |
| [Universal Converter](https://github.com/Yung1sclan/Universal-Converter) | Batch convert images, audio, video and text documents on Windows. |
| [DropZone](https://github.com/Yung1sclan/DropZone) | Keep files, images and text on a temporary drag-and-drop shelf. |
| [Pinpoint](https://github.com/Yung1sclan/Pinpoint) | Pin windows, adjust opacity and restore saved window positions. |
| [Space](https://github.com/Yung1sclan/Space) | Explore disk usage, find duplicates and compare folder scans. |

## Clone all nine

```sh
git clone --recurse-submodules https://github.com/Yung1sclan/Apps.git
```

For an existing checkout run `git submodule update --init --recursive`. Each repository includes its own build instructions and tests. Build from the app's directory in PowerShell 7 on Windows with the .NET 8 SDK. Keep the directory names unchanged for companion app shortcuts.
