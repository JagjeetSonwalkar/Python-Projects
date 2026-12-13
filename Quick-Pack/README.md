# 📦 Quick-Pack — Secure Folder Packer / Unpacker

Packs a folder into a single file and restores it later, with optional **AES-256 encryption** and **zlib compression**.

## Features
- Recursive pack/unpack, including empty folders
- Optional per-file AES-256 encryption (key derived with PBKDF2)
- zlib compression, large-file support
- Auto-named packed/unpacked outputs, progress bar
- Error logging and an unpack log
- Built-in help

## Techniques
Custom binary container format (`struct`), key derivation (PBKDF2 + SHA-256), symmetric encryption, streaming I/O, `pathlib`, type hints, exception handling

## Run
```bash
pip install pycryptodome
python QuickPack.py
```

## Tools
Python · PyCryptodome (AES, PBKDF2, SHA256) · zlib · struct · hashlib · pathlib

> Related: a Java version of the same idea is in `Java-Projects/FPU`.
