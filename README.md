# Windows apps

Download a Windows x64 executable or open its source repository. The apps include .NET. Save companion apps together in a dedicated folder so they can find each other. Universal Converter needs [additional tools](https://github.com/Yung1sclan/Universal-Converter#download).

| App | What it does | Windows x64 |
| --- | --- | --- |
| [Flow](https://github.com/Yung1sclan/Flow) | Automate Windows tasks with triggers for apps, files, time and disk space. | [Download](https://github.com/Yung1sclan/Flow/releases/latest/download/Flow.exe) |
| [Mixdown](https://github.com/Yung1sclan/Mixdown) | Control per-app volume and save mixes for each Windows audio output. | [Download](https://github.com/Yung1sclan/Mixdown/releases/latest/download/Mixdown.exe) |
| [Relay](https://github.com/Yung1sclan/Relay) | Use a phone browser to control media and send text to a Windows PC over private Wi-Fi. | [Download](https://github.com/Yung1sclan/Relay/releases/latest/download/Relay.exe) |
| [Capture](https://github.com/Yung1sclan/Capture) | Capture, annotate and search screenshots with Windows OCR. | [Download](https://github.com/Yung1sclan/Capture/releases/latest/download/Capture.exe) |
| [SaveVault](https://github.com/Yung1sclan/SaveVault) | Back up game saves to versioned ZIP archives and restore earlier versions. | [Download](https://github.com/Yung1sclan/SaveVault/releases/latest/download/SaveVault.exe) |
| [Universal Converter](https://github.com/Yung1sclan/Universal-Converter) | Batch convert images, audio, video and text documents on Windows. | [Download](https://github.com/Yung1sclan/Universal-Converter/releases/latest/download/Universal-Converter.exe) |
| [DropZone](https://github.com/Yung1sclan/DropZone) | Keep files, images and text on a temporary drag-and-drop shelf. | [Download](https://github.com/Yung1sclan/DropZone/releases/latest/download/DropZone.exe) |
| [Pinpoint](https://github.com/Yung1sclan/Pinpoint) | Pin windows, adjust opacity and restore saved window positions. | [Download](https://github.com/Yung1sclan/Pinpoint/releases/latest/download/Pinpoint.exe) |
| [Space](https://github.com/Yung1sclan/Space) | Explore disk usage, find duplicates and compare folder scans. | [Download](https://github.com/Yung1sclan/Space/releases/latest/download/Space.exe) |

## Clone all nine

```sh
git clone --recurse-submodules https://github.com/Yung1sclan/Apps.git
```

For an existing checkout run `git submodule update --init --recursive`. Each repository includes its own build instructions and tests. Build from the app's directory in PowerShell 7 on Windows with the .NET 8 SDK. Keep the directory names unchanged for companion app shortcuts.
