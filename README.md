# ClearScribe

> Turns a folder of lecture or meeting recordings into text transcripts, subtitles and timestamped Markdown, on your own machine, with no cloud upload.

![ClearScribe transcribing a folder of recordings](clearscribe/screenshots/clearscribe-demo.gif)

**Live demo:** none. ClearScribe is a desktop app, so it runs locally with the steps below.

## Features

- Scans a folder and its subfolders for audio and video recordings.
- Transcribes with faster-whisper on the CPU, model `tiny` through `large-v3`.
- Set a language code, or clear the field to let the model detect it.
- Exports TXT, SRT, VTT and timestamped Markdown, together or separately.
- Shows per-file progress in the desktop window.
- Records a failed file and carries on with the rest of the folder.
- Writes `SUMMARY.md` and `summary.json` with files, durations, word counts, output names and errors.
- Same pipeline from the command line, without the window.

## Tech Stack

- Desktop UI: PyQt6
- Speech to text: faster-whisper (CTranslate2 backend), Whisper models running locally
- Media decoding: ffmpeg
- Language: Python 3.13

## Getting Started

### Prerequisites

- Python 3.13
- ffmpeg on your PATH (`ffmpeg -version` should print a version)
- Disk space for model files: `tiny` is a few tens of MB, `large-v3` is a few GB
- No GPU required

### Installation

```bash
git clone https://github.com/Jyotishaaryan/ClearScribe.git
cd ClearScribe/clearscribe        # the project lives in this folder
python3.13 -m venv .venv
source .venv/bin/activate         # Windows PowerShell: .\.venv\Scripts\Activate.ps1
pip install faster-whisper numpy PyQt6
```

Install ffmpeg separately if it is missing: `sudo apt install ffmpeg` on Ubuntu, `brew install ffmpeg` on macOS.

### Environment Variables

None. There is no API key and no upload step; transcription runs on your machine.

### Usage

Desktop window:

```bash
python -m clearscribe.gui
```

1. Click **Browse...** and pick a folder of recordings.
2. Choose a model. The default is `tiny`.
3. Set the language, or clear the field for automatic detection.
4. Tick the output formats you want.
5. Click **Transcribe folder**.

Command line:

```bash
python -m clearscribe.batch "demo-input" --model tiny --language en
```

Outputs are written to a `clearscribe-out` folder inside the folder you picked.

## Screenshots

| Batch window, after a run |
|---|
| ![ClearScribe batch window](clearscribe/screenshots/clearscribe-window.png) |

That is the real window after transcribing `demo-input` (two short public-domain clips) with the `tiny` model.

## Folder Structure

```
ClearScribe/
└── clearscribe/              # the project: run every command from this folder
    ├── clearscribe/          # ClearScribe package
    │   ├── gui.py            # the desktop window
    │   ├── batch.py          # folder scan, transcription loop, summary
    │   ├── markdown_export.py
    │   └── srt_export.py     # TXT, SRT and VTT writers
    ├── buzz/                 # upstream Buzz code this project forks
    ├── demo-input/           # two short clips for a first run
    ├── demo-output/          # example output committed for reference
    ├── screenshots/          # images used in this README
    ├── tests/
    └── README.md             # longer setup notes for Linux, macOS and Windows
```

## Known limitations

- Exports overwrite files with the same name, so use a fresh output folder per run.
- No pause or cancel control in this version.
- The Markdown export is a timestamped transcript, not an AI-written summary.

## Contributing

Pull requests are welcome. For bigger changes, open an issue first.

## License

MIT. ClearScribe is a fork of [Buzz](https://github.com/chidiwilliams/buzz) by Chidi Williams, and the upstream MIT copyright notice covers the code inherited from it. The ClearScribe additions are by Jyotish Aaryan.

## Author

**Jyotish Aaryan**

- GitHub: [github.com/Jyotishaaryan](https://github.com/Jyotishaaryan)
