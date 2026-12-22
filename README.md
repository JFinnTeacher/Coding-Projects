# Vibe-Coded-Tools

A collection of small tools I built with AI help. Most are Python desktop apps with a Tkinter or CustomTkinter interface. Each one lives in its own folder.

**Status key:** **Active**: still being worked on · **Finished**: works and does what it set out to do · **Experiment**: a stub or try-out, not a usable tool

## Tools

| Tool | What it does | Status |
|---|---|---|
| [Base64 Encoder/Decoder](Basecode/) | Window that encodes and decodes text as Base64 (once or twice) and copies the result. | Finished |
| [Engineering Calculators](Engineering%20Calculators/) | Electronics calculators for Ohm's law, resistor colour codes, potential dividers, series/parallel resistance and LED resistors. | Finished |
| [MarkItDown GUI Converter](Markdown%20converter/) | Converts PDF, Word, PowerPoint, Excel, text and HTML files to Markdown using Microsoft's MarkItDown, with a preview. Also includes a standalone Markdown viewer. | Finished |
| [School Application](School%20Application/) | Classroom toolkit with a countdown timer, random name picker and group maker, and a tournament bracket tracker. | Active |
| [Create Passphrase List](Create%20Passphrase%20List/) | Word-list cleanup script that strips leading numbers and tidies lists for a passphrase generator. The generator itself is not written yet. | Active |
| [Comicrack SQL Launcher](Comicrack%20SQL%20Launcher/) | Planned launcher to set up an SQL database for ComicRack and start ComicRack. So far only a skeleton exists. | Experiment |

## How to run

All tools need Python 3. Run each command from the repo root.

### Base64 Encoder/Decoder

No extra packages needed.

```bash
python Basecode/encodedecode.py
```

### Engineering Calculators

No extra packages needed.

```bash
python "Engineering Calculators/EngineeringCalc.py"
```

### MarkItDown GUI Converter

Needs Python 3.11–3.14. It won't install on Python 3.15 yet, because markitdown depends on `onnxruntime` and that has no Python 3.15 build.

```bash
cd "Markdown converter"
pip install -r requirements.txt
python markitdown_gui.py      # the converter
python markdown_viewer.py     # the standalone viewer
```

To build a Windows .exe, run `python build.py`. This needs PyInstaller and a `venv` folder inside the tool's folder.

### School Application

```bash
cd "School Application"
pip install -r requirements.txt
python main.py
```

Settings such as theme colours, default timer length and sounds are in `config.ini`. To build a Windows .exe with PyInstaller, run `build.bat`.

### Create Passphrase List

```bash
pip install -r "Create Passphrase List/requirements.txt"
python "Create Passphrase List/Cleanup Word List.py" <input_folder> <output_folder>
```

The script cleans every `.txt` word list in the input folder. The word lists are no longer stored in this repo, so you need to supply your own.

### Comicrack SQL Launcher

Nothing to run yet. `python-launcher-1/` holds only a placeholder `Launcher` class and a test.

## License

MIT. See [LICENSE](LICENSE).
