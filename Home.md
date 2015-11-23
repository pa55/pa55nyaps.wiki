# Technical explanation -- data encryption and decryption

This article describes, in pseudo-code, the data encryption and decryption processes used in PA55 NYAPS. Such encryption/decryption processes are applied to password settings database files and (optionally) to QR codes corresponding to generated passwords.

## Cryptosystem and parameters

* **Cryptosystem**: AES in CTR (counter) mode.
* **HMAC**: HMAC with SHA 256-bits.
* **Cryptosystem key size**: 128-bits.
* **Cryptosystem salt and initialisation vector sizes**: 128-bits.
* **HMAC key size**: 256-bits.

The encryption and decryption processes use HMAC for message integrity check. Without HMAC, AES in CTR mode is unable to determine if a ciphertext has been tampered with, intentionally or otherwise.

## Encryption process pseudo-code

```
encryptWithHmac(data, password) {
    salt = generateRandomData(saltSize);
    iv = generateRandomData(ivSize);
    concatenatedKeys = PBKDF2(password, salt, keySize + hmacKeySize);
    encryptionKey = concatenatedKeys[0-keySize);
    hmacKey = concatenatedKeys[keySize-hmacKeySize);

    aesCipher = initialiseAESCipher(encryptionKey);
    ciphertext.ciphertext = aesCipher.encrypt(data);
    ciphertext.keySize = keySize;
    ciphertext.hmacKeySize = hmacKeySize;
    ciphertext.salt = salt;
    ciphertext.iv = iv;
    ciphertext.saltSize = sizeOf(ciphertext.salt);
    ciphertext.ivSize = sizeOf(ciphertext.iv);
    ciphertext.hmac = generateHMAC(hmacKey, ciphertext.salt, ciphertext.iv, ciphertext.ciphertext);
    return ciphertext;
}
```

In short, a random salt and a random initialisation vector are generated. The salt is then used along with the supplied password to generate (through password-based key derivation function) two concatenated keys. The first key is the encryption key while the second key is the HMAC key. The data is then encrypted using AES in CTR mode, initialised with the initialisation vector. An HMAC is computed over the random salt, the random initialisation vector and the ciphertext.

## Decryption process pseudo-code

```
decryptWithHmac(ciphertext, password) {
    concatenatedKeys = PBKDF2(password, ciphertext.salt, keySize + hmacKeySize);
    encryptionKey = concatenatedKeys[0-ciphertext.keySize);
    hmacKey = concatenatedKeys[ciphertext.keySize-ciphertext.hmacKeySize);

    if(ciphertext.hmac is present) {
        computedHmac = generateHMAC(hmacKey, ciphertext.salt, ciphertext.iv, ciphertext.ciphertext);
        if(computedHmac!=ciphertext.hmac) {
            failAndAbortDecryption(); //message integrity check failed
        }
    }
    aesCipher = initialiseAESCipher(encryptionKey);
    return aesCipher.decrypt(ciphertext.ciphertext);
}
```

In short, the stored salt is used along with the supplied password to generate (through password-based key derivation function) two concatenated keys. The first key is the encryption key while the second key is the HMAC key. If the given ciphertext object contains an HMAC then an HMAC is computed over the stored salt, the stored initialisation vector and the ciphertext to verify if the stored HMAC is the same as the computed one. If the verification passes then the data is decrypted using AES in CTR mode, initialised with the initialisation vector.

