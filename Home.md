# Welcome to the pa55nyaps wiki!

This wiki will explain various aspects of the PA55 NYAPS open-source projects.

## The different versions

* **The main reference implementation** in Java is available [here](https://github.com/pa55/pa55nyaps).
* **The iOS implementation** in Objective C is available [here](https://github.com/pa55/pa55nyaps-ios).

## Explanations of core algorithms

* **File and QR code encryption and decryption** is described [[here|Data-encryption-and-decryption]].
* **Deterministic password generation** is described [[here|Deterministic-password-generation]].

### Encryption libraries used

* Open-source Bouncy Castle in Java.
* Apple Common Crypto in Objective C.

**_Note that PA55 NYAPS DOES NOT define any encryption methods of its own but relies on standard AES 128-bits in counter (CTR) mode as implemented by the third-party open-source encryption libraries._**