# MiiraCrypt

**Release v.3.1A**

MiiraCrypt is a desktop file encryption utility written in **Rust**, designed to provide secure file encryption and decryption through a clean, minimalistic graphical interface.

## Features

- **AES-256-GCM** authenticated encryption.
- **Argon2id** password-based key derivation.
- Support for encrypting and decrypting multiple files.
- 20 interface languages.
- Password confirmation during encryption.
- File integrity and authentication verification.
- Progress indicator and operation statistics.
- Protection against accidental output-file overwriting.
- Dark-themed graphical interface.
- Windows desktop support.

## Cryptography

MiiraCrypt uses:

| Component | Technology |
|---|---|
| Encryption | AES-256-GCM |
| Key derivation | Argon2id |
| Salt | 16 bytes |
| Nonce | 12 bytes |
| Authentication tag | 16 bytes |
| Output format | MIIRA01 |

Each encrypted file receives a unique random salt and nonce.

## Technology Stack

- Rust
- egui
- eframe
- AES-GCM
- Argon2
- rand

## Installation

Download the latest release from the GitHub Releases section.

Alternatively, build from source:

```bash
git clone https://github.com/albertsonj012-lang/MiiraCrypt
cd MiiraCrypt
miiracrypt.exe (".\miiracrypt.exe" for PowerShell)
```

The executable will be available in:

```text
target/release/
```

## Security Notice

- Keep your passwords safe. Encrypted files cannot be recovered without the correct password.
- Always keep backups of important files.
- Verify encrypted and decrypted files before deleting originals.
- MiiraCrypt does not automatically delete source files.

## Project Status

**Version:** Release v.3.1A

**Platform:** Windows

**License:** Not specified yet.

---

*MiiraCrypt — Secure your files. Protect your data.*
