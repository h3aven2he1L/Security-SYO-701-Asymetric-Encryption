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
<img width="1920" height="951" alt="Screenshot_30" src="https://github.com/user-attachments/assets/2423f765-4002-486f-8c45-d3a540550c75" />


### Public-key extraction
<img width="1920" height="957" alt="Screenshot_31" src="https://github.com/user-attachments/assets/c918de27-202b-4555-8db5-444ea5755471" />


### Creation of text file info.txt
<img width="1920" height="947" alt="Screenshot_32" src="https://github.com/user-attachments/assets/2a2f6302-6b2c-471b-8b96-33aa2dfbe360" />


### Encrypting info.txt
<img width="1920" height="951" alt="Screenshot_33" src="https://github.com/user-attachments/assets/f28da89a-5709-4d3e-a715-d964cdeff02b" />


### Decrypting the encrypted .bin file
<img width="1920" height="941" alt="Screenshot_34" src="https://github.com/user-attachments/assets/c05f2fa7-9187-41ea-8974-e98c6ec363ad" />

