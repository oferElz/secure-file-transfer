# Secure File Transfer

**A desktop app that encrypts and signs a file, so it can be opened with a shared passphrase, and changes to the encrypted file are detected.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Tkinter](https://img.shields.io/badge/Tkinter-GUI-4B8BBE)

A cryptography course project. We wrote the algorithms ourselves in Python, without a cryptography library, to understand how each step works. Only SHA-256 and HMAC come from Python's standard library.

| Sender | Receiver |
|---|---|
| ![Sender tab after encrypting a file](docs/sender.png) | ![Receiver tab after opening the file](docs/receiver.png) |

## How it works

```mermaid
flowchart LR
  F["File"] --> E["Encrypt<br/>IDEA in CBC mode"]
  K["Random session key"] --> E
  K --> W["Protect the key<br/>Merkle–Hellman knapsack"]
  E --> S["Sign<br/>ECDSA"]
  E --> B["One secure file"]
  W --> B
  S --> B
```

**Sending**

1. A new random 128-bit session key is created for every file.
2. The file is encrypted with that key.
3. The session key is encrypted too, so it can travel with the file.
4. The encrypted file is signed.
5. Everything is packed into one file.

**Receiving**

1. The signature is checked first. If the encrypted data was changed, the app stops with an error.
2. The session key is recovered with the shared passphrase.
3. The file is decrypted.

## What we implemented

| Part | Algorithm | The math behind it |
|---|---|---|
| **File encryption** | [IDEA](crypto/idea.py), 8.5 rounds with 52 subkeys | Mixes XOR, addition modulo 2¹⁶ and multiplication modulo 2¹⁶ + 1 |
| **Linking the blocks** | [CBC mode](crypto/cbc.py) | Each block is combined with the previous encrypted block |
| **Key protection** | [Merkle–Hellman knapsack](core/key_exchange.py) | A subset-sum problem that is easy to solve only with the private key |
| **Digital signature** | [ECDSA](core/signature.py) on the secp192r1 curve | Point addition and multiplication on an elliptic curve |

## Tested

- IDEA gives the expected result for a published test vector.
- A standard cryptography library accepts our ECDSA signatures.
- A 3 MB file was encrypted and decrypted back to an identical copy in about 8 seconds.
- Changing one bit of an encrypted file is detected.

## Run it

You need Python 3.9 or later with Tkinter, which is included in most Python installations. There is nothing else to install.

```bash
git clone https://github.com/oferElz/secure-file-transfer.git
cd secure-file-transfer
python main.py
```

1. In the **Sender** tab, choose a file, choose where to save the result, enter a passphrase and click **Run**.
2. In the **Receiver** tab, choose the file you created, enter the same passphrase and click **Run**.

## Limitations

This project is for learning. Please don't use it to protect real data.

- The Merkle–Hellman knapsack was broken in the 1980s. We chose it to study the idea, not for security.
- The signature shows that the file was not damaged or changed by accident, but it doesn't prove who sent it, because the public key travels inside the same file.
- A wrong passphrase produces an unreadable file instead of an error.
- Files are padded with zero bytes, so a file that ends with zero bytes loses them after decryption.

## Code

| Folder | What's inside |
|---|---|
| [`crypto`](crypto) | IDEA and CBC |
| [`core`](core) | Key protection, signatures, and sending and receiving |
| [`gui`](gui) | The desktop window |

## Team

Ofer Elzara, Oran Efroni, David Zorin and Tomer Rotman.

The project was first developed in [oranefroni10/CryptoProject](https://github.com/oranefroni10/CryptoProject).
