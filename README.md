# MantOS DupPurge

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Tkinter](https://img.shields.io/badge/Tkinter-GUI-2563EB?style=for-the-badge&logo=python&logoColor=white)](https://docs.python.org/3/library/tkinter.html)
[![Pillow](https://img.shields.io/badge/Pillow-Pixel_Hash-059669?style=for-the-badge&logo=python&logoColor=white)](https://python-pillow.org/)

A recursive duplicate image cleaner built with Python, Tkinter, Pillow, and MD5 pixel hashing that scans nested directories and removes duplicate photos while keeping the first copy intact.

![MantOS DupPurge Preview](screenshots/preview.png)

---

## Why This Project?

Nested photo archives accumulate copies across subdirectories over time, wasting gigabytes of disk space.

* Walks subdirectories recursively with `os.walk`, fingerprints images via normalized 8x8 grayscale MD5 hashes, and removes extra duplicates automatically.
* Retains the original copy of every unique image and reports total removed files.

---

## Features

| Feature | Description | Status |
|---|---|---|
| Recursive Directory Scan | Walks all subfolders via `os.walk` checking PNG, JPG, JPEG, GIF, BMP, and TIFF images. | Complete |
| Perceptual MD5 Fingerprinting | Normalizes each image to 8x8 grayscale before computing `hashlib.md5` to catch identical images reliably. | Complete |
| One-Click Cleanup | Removes redundant duplicate files cleanly while keeping the first occurrence safe. | Complete |

---

## Tech Stack & Dependencies

| Layer | Technology | Purpose |
|---|---|---|
| Core GUI | Python `tkinter` (`filedialog`, `messagebox`) | Directory picker, summary alert, and Help window |
| Deduplication | `Pillow` + `hashlib` + `os.walk` | Recursive perceptual MD5 hashing and file cleanup |

---

## Project Structure

```text
MantOS DupPurge/
├── MantOS_DupPurge.py                     # Application source & entry point
├── LICENSE                                # MIT License
├── README.md                             
├── .gitignore                            
├── assets/
│   └── icons/
│       └── my_icon.ico
├── docs/
│   ├── HOW_TO_USE.txt
│   └── LICENSE.txt
├── MantOS - DupPurge Setup.exe        # Signed Windows installer
└── screenshots/
    └── preview.png
```

---

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/mantrariziya/DupPurge.git
   cd DupPurge
   ```
2. Install required Python packages:
   ```bash
   pip install pillow
   ```
3. Run the application:
   ```bash
   python MantOS_DupPurge.py
   ```
4. Optional (Windows): Install via `MantOS - DupPurge Setup.exe` (also available in **Releases**).

---

## Author

Mantra Riziya

[![Portfolio](https://img.shields.io/badge/Portfolio-mantos.in-22D3EE?style=flat&logo=googlechrome&logoColor=white)](https://mantos.in)
[![GitHub](https://img.shields.io/badge/GitHub-mantrariziya-181717?style=flat&logo=github)](https://github.com/mantrariziya)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-mantra--riziya-0A66C2?style=flat&logo=linkedin)](https://linkedin.com/in/mantra-riziya-7aa1752b6)
[![Email](https://img.shields.io/badge/Email-riziyamantra@gmail.com-D14836?style=flat&logo=gmail)](mailto:riziyamantra@gmail.com)

---

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
