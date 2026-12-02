+++
date = '2026-12-02T14:44:30+08:00'
draft = true
title = 'Openssl Simple Encrypt'
+++

# Encryption and Decryption

## Requirements

- openssl cli
- plain text to be encrypted
- random string to be a key

---

## Random Key

Generate  key via openssl (heximal) with 128 bytes

As we assign it as heximal format, so totally 258 bytes in file

```sh
openssl rand -hex -out encryption.key 128
```

---

## Encrypt

Then use this random string as key to encrypt. (Given a plain text file or any other file)

```sh
# write some plain text into input file
echo 'hello world'> input.txt

# use aes-256-cbc algorithm to encrypt it
openssl aes-256-cbc -e -pbkdf2 -in input.txt -out output.enc -kfile encryption.key
```

- `-e` means encrypt
- `-pbkdf2` Use PBKDF2 algorithm with a default iteration count of 10000 unless otherwise specified by the -iter command line option.
- `-in` input file to be encrypted
- `-out` output cipher
- `-kfile` key file

To indicate that the output.enc is a encrypted file, I use enc extend here.

Check the encrypted file

```sh
cat output.enc
# Salted___،�X���ҵX��x��7
```

It's a binary file so that we can not read it directly (we have to decrypted it)

---

## Decrypt

```sh
openssl aes-256-cbc -d -pbkdf2 -in output.enc -out output.dec -kfile encryption.key
```

As you can see, the encrypted file become the input file and we use flag `-d` means we want to use this algorithm and key to decrypted the input file.

Then we can see the output.dec (extend dec means decrypted file)

```sh
cat output.dec
# hello world
```

---

## Manual Password & base64

For some data that you want to encrypt fast and encoded with base64. You can follow steps as below

```sh
openssl aes-256-cbc -e -pbkdf2 -in input.txt -out output.enc -a
# enter AES-256-CBC encryption password:
# Verifying - enter AES-256-CBC encryption password:
```

Note that without the `-k` and `-kfile` flag, we need to enter the password manually

`-a` means encode with base64, you can also use `-base64` flag to make it more clear

```sh
cat output.enc
# U2FsdGVkX1/NUaZWAeeXxOXGt8TX34644RyMMx0BcdMBZd2k1y9+16u3EPbKnKC2
```

Then we can just decrypted this file with password

```sh
openssl aes-256-cbc -a -d -pbkdf2 -in output.enc -out output.dec -k 123456

cat output.dec
# this is a simple file
```

Use `-k <key>` to decrypt this file
Note that make use `-a` flag here, or we will get an error like this `bad magic number`
