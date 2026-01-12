# Polyglot File Construction: JPG + PDF + MP4

Creating a file that is valid in multiple formats simultaneously is a fascinating challenge in computer science known as a **polyglot**. This project explores the exploitation of file parsers to create a single binary that functions as a JPG image, an MP4 video, and a PDF document.

---

## 🛠 How Polyglots Work

A polyglot file relies on three fundamental techniques to trick different software parsers:

* **Header Stacking:** Some formats (like ZIP or PDF) look for metadata at the *end* of the file, allowing a different format (like JPG) to occupy the *beginning*.
* **Comments/Padding:** Many formats allow "comment" sections where software ignores internal data. This space can be used to hide the code of a secondary format.
* **Offsets:** Certain formats allow the "actual" data to start after a specific byte count, leaving room for a different file header at the very top.

---

## 🏗 The Challenge: JPG + PDF + MP4

Creating a "triple" polyglot is complex due to conflicting structural requirements:

### 1. The JPG Part
JPGs must start with the hex bytes `FF D8 FF`. To hide other data, we utilize **Application Markers** (like `COM` or `APP0`) to store the PDF and MP4 data as "junk" that the image viewer ignores.

### 2. The PDF Part
PDF readers are highly "forgiving." A reader typically scans the first **1,024 bytes** for the `%PDF-` header. This provides a window to store the JPG and MP4 headers before the PDF structure officially begins.

### 3. The MP4 Part
MP4s are based on "atoms" or "boxes" and are the most restrictive. They generally expect an `ftyp` box at the start. To succeed, other formats must be wrapped inside a `free` (skip) box or a metadata comment box within the MP4 structure.

---

## 🚀 Quick Start: The "Binary Append" Method

For a simple **JPG-PDF** hybrid, you can use a "parasitic" binary append via the command line.

### Windows (CMD)
```cmd
copy /b cat.jpg + cat.pdf output_polyglot.jpg
