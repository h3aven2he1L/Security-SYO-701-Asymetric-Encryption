# Security+ SYO-701 Asymetric-Encryption
## Overview
This repo demonstrates asymmetric encryption using ```OpenSSL``` and the ```RSA``` algorthm. The purpose of the Lab is to understand how public and private keys are generated and how they are used for crypographic operations.

## What is Asymmetric Encyption?
Asymmetric encryption, also known as public-key cryptography, is a type of encryption that uses a pair of keys to encrypt and decrypt data. The pair of keys includes a public key, which can be shared with anyone, and a private key, which is kept secret by the owner.

In asymmetric encryption, the sender uses the recipient's public key to encrypt the data. The recipient then uses their private key to decrypt the data. This approach allows for secure communication between two parties without the need for both parties to have the same secret key.

## Lab steps:
### 1. Generate Key-pair
```bash
openssl genrsa -out private.key 2048
```

### 2. Extract public.key from private.key
```bash
openssl rsa -in private.key -pubin -out public.key
```

### 3. Create a text file
```bash
echo "username: oreo | pass: oreo123" > info.txt
```

### 4. Encrypt the text file
```bash
openssl pkeyutl -encrypt -pubin -inkey public.key -in info.txt -out encrypted_info.bin
```

### 5. Decrypt the encrypted file
```bash
openssl pkeyutl -decrypt -inkey private.key -in encrypted_info.bin -out decrypted_info.txt
```

## My Lab results:
### Generating key-pair
<img width="1920" height="951" alt="Screenshot_30" src="images/Screenshot_30.png" />


### Public-key extraction
<img width="1920" height="957" alt="Screenshot_31" src="images/Screenshot_31.png" />


### Creation of text file info.txt
<img width="1920" height="947" alt="Screenshot_32" src="images/Screenshot_32.png" />


### Encrypting info.txt
<img width="1920" height="951" alt="Screenshot_33" src="images/Screenshot_33.png" />


### Decrypting the encrypted .bin file
<img width="1920" height="941" alt="Screenshot_34" src="images/Screenshot_34.png" />

