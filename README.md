# 📎 PDF Merger

Merge all the PDFs in a folder into one file. You choose the order with file name prefixes: `A_`, `B_`, `C_` …

Everything stays on your computer. Your PDFs are never uploaded anywhere.

Pick the version that suits you:

| Version | Python needed? | Internet needed? | Best for |
|---|---|---|---|
| 🌐 **PDF Merger online** | No | Yes | Quick use, just open the link |
| 💾 **PDF Merger offline** | No | No | Working without Wi-Fi, USB sticks, sharing by email |
| 📓 **Jupyter notebook** | Yes | Only to install `pypdf` | People who already use Python |

## Table of Contents

- [Use It Without Python](#use-it-without-python)
- [Features](#features)
- [How the Ordering Works](#how-the-ordering-works)
- [Project Structure](#project-structure)
- [Getting Started (Jupyter Notebook)](#getting-started-jupyter-notebook)
- [Usage](#usage)
- [Example](#example)
- [Sharing by Email](#sharing-by-email)
- [Troubleshooting](#troubleshooting)
- [Tips](#tips)
- [Built With](#built-with)

## Use It Without Python

### 🌐 PDF Merger online

1. Open **[PDF Merger online](https://kwindati.github.io/PDF-Merger/PDF%20Merger%20online.html)**.
2. Drag your PDFs into the box, or click it to choose files.
3. Use the ↑ ↓ buttons to reorder, or ✕ to remove a file.
4. Click **Merge PDFs**. The merged file downloads to your computer.

This page needs an internet connection to open, because it loads a small PDF library from the web.

### 💾 PDF Merger offline

1. In this repository, open **`PDF Merger offline.html`** and click the **Download raw file** button (the download icon at the top right of the file view).
2. Save it anywhere on your computer.
3. Double-click it. It opens in your browser and needs no internet.
4. Drag in your PDFs and click **Merge PDFs**.

The PDF library is built into this file, so it is larger (about 520 KB) and works with Wi-Fi turned off.

> If the file opens as text instead of a web page, right-click it, choose **Open with**, and pick Chrome, Edge or Firefox.

## Features

- Merges every PDF in a folder with one click (web versions) or one cell run (notebook)
- Control the order with simple prefixes: `A_`, `B_`, `C_` …
- Natural number sorting (`A_file2.pdf` comes before `A_file10.pdf`)
- Files without a prefix are added at the end
- Web versions: drag and drop, plus manual reordering with ↑ ↓ buttons
- Notebook: adds a bookmark for each source file in the merged PDF
- Notebook: saves `merged.pdf` in the same folder and never re-merges an old output file
- Works offline (offline version and notebook)

## How the Ordering Works

Files are sorted by the prefix letter first, then by name.

| File name | Merge position |
|---|---|
| `A_first.pdf` | 1 |
| `B_second.pdf` | 2 |
| `C_third.pdf` | 3 |
| `notes.pdf` (no prefix) | last |

The prefix is one letter followed by an underscore, and it is not case sensitive.

## Project Structure

```
PDF-Merger/
├── PDF Merger online.html     # Browser version, needs internet
├── PDF Merger offline.html    # Browser version, works offline
├── pdf_merger.ipynb           # The notebook with the merge code
├── examples/                  # Sample PDFs (A_first.pdf, B_second.pdf, C_third.pdf)
├── requirements.txt
└── README.md
```

## Getting Started (Jupyter Notebook)

**Requirements:** Python 3.8 or newer and Jupyter.

```bash
git clone https://github.com/Kwindati/PDF-Merger.git
cd PDF-Merger
jupyter notebook
```

Then open `pdf_merger.ipynb`.

## Usage

1. Run the first code cell once to install the dependency:
   ```python
   %pip install pypdf
   ```
2. In the next cell, set the folder that contains your PDFs:
   ```python
   FOLDER = r"C:\Users\you\Documents\my_pdfs"
   ```
3. Run the cell. It prints the merge order and saves `merged.pdf` in that folder.

By default `FOLDER = r"examples"`, so you can run the notebook right away on the sample files.

## Example

Input files in the `examples` folder:

```
A_first.pdf
B_second.pdf
C_third.pdf
```

Output:

```
Merge order:
  1. A_first.pdf
  2. B_second.pdf
  3. C_third.pdf

Saved: examples/merged.pdf
```

## Sharing by Email

You can attach **`PDF Merger offline.html`** to an email.

- Some email services block `.html` attachments. If that happens, zip the file first (on Windows: right-click → **Send to → Compressed (zipped) folder**).
- The recipient should save the file to their computer and double-click it. It may not work from the email preview.
- Or simply send the link to the online version.

## Troubleshooting

| Problem | Fix |
|---|---|
| Online page says "The PDF library could not load" | Check your internet connection and reload, or use the offline version |
| Offline file opens as text | Right-click → **Open with** → your browser |
| "Could not read …" message (web versions) | That PDF may be damaged or password-protected. Remove its password and try again |
| `ModuleNotFoundError: No module named 'pypdf'` | Run `%pip install pypdf`, then restart the kernel |
| `Folder not found` | Use the folder that contains the PDFs, not a single file |
| `No PDF files found` | Check that the PDFs are directly inside the folder, not in a subfolder |
| `PermissionError` | Close `merged.pdf` if it is open in a PDF viewer |
| Read errors with OneDrive files | Set the folder to "Always keep on this device" so the files are downloaded |

## Tips

- To remove pages, merge first, then print the merged PDF and select the pages you want.
- On Windows you can paste the path with or without quotes.
- To change the order, rename the files and run again, or use the ↑ ↓ buttons in the web versions.

## Built With

- [pypdf](https://pypi.org/project/pypdf/) for reading and writing PDFs in the notebook
- [pdf-lib](https://pdf-lib.js.org/) (MIT License) for the browser versions
