This article explains, in pseudo-code, how passwords are generated deterministically from a master secret and password generation settings.

## Part 1: generating a deterministic byte stream

The following pseudo-code function `generateStreamForPassword` actually does not exist. It is shown here to explain the steps in generating the password.

```
generateStreamForPassword(masterSecret, passwordEntry.notes, issue, length, characterTypes) {
    dynamicHint = passwordEntry.notes + issue + length; //string concatenation
    for (characterType in characterTypes) {
        if(characterType is required) {
            dynamicHint += characterSet(characterType); //the entire character set for this type, e.g., [0-9] for "digits"
        }
    }
    return PBKDF2(masterSecret, dynamicHint, AESCryptoststem.keySize * 2);
}
```

Expressed in words, entries from the notes for each password entry are concatenated (in a pre-determined, fixed order) along with the issue number and the desired length to initialise the dynamic hint. The dynamic hint is then concatenated with the character sets corresponding to each selected character type. The master secret and this dynamic hint is then used (by PBKDF2) to generate a byte stream of size twice that of the key size of the AES (128-bits) cryptosystem.

## Part 2: using the deterministic stream to generate deterministic passwords

The following pseudo-code function `generatePasswordUsingStream` actually does not exist. It is shown here to explain the steps in generating the password. We also do not explain the conditions for maximum constraint checking because maximum constraints are not used even though the code actually implements them.

```
generatePasswordUsingStream(pwdStream, characterTypes, length) {
    intermediate = empty string of maximum size length;
    concatenatedCharsets = empty string;
    characterSelectorSeed = pwdStream[0 AESCryptosystem.keySize);
    shuffleSeed = pwdStream[AESCryptosystem.keySize AESCryptosystem.keySize*2);
    aesRandom1 = AESRandom(characterSelectorSeed);
    aesRandom2 = AESRandom(shuffleSeed);
    for (characterType in characterTypes) {
        charset = characterSet(characterType);
        concatenatedCharsets += charset;
        for (minimumConstraint = 0; minimumConstraint < characterType.minimum; minimumConstraints++) {
            intermediate += charset.charAt(aesRandom1.nextUnsignedByte() mod length(charset)); 
        }
    }
    while(length(intermediate) < length) {
        intermediate += charset.charAt(aesRandom1.nextUnsignedShort() mod length(concatenatedCharsets));
    }
    return shuffle(intermediate, aesRandom2); //Knuth's shuffle with aesRandom2 as the random generator
}
```

Expressed in words, the given byte stream is sliced in half. Each 128-bits block is used to initialise a AES-based random number generator: a character selector and a shuffler, respectively. For each entry in the selected characterTypes, the minimum required number of characters are picked at random using the character selector and appended to the intermediate string. While the size of the intermediate string is less than that of the desired password length, characters are picked at random from the concatenation of character sets corresponding to the selected character types. Finally, the characters in the intermediate string is shuffled using a Knuth's shuffle seeded by the shuffler.

### AES random generator

The AES based random number generator uses an AES cryptosystem (128-bits) set to CTR mode, initialised with a 128-bits key and a zeroed initialisation vector. Thereafter, on each call to the `next()` function of the random generator the counter is advanced and a zeroed plaintext is XORed to generate a ciphertext, which, in essence, corresponds to the corresponding AES 128-bits cipher block. Since, the `next()` function generates 128-bits random numbers, we buffer those bits so that we can extract 32-bits and 8-bits unsigned integers and bytes respectively without having to waste the remaining bits of the 128-bits random cipher block.