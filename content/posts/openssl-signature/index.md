+++
date = '2026-12-02T16:11:57+08:00'
draft = true
title = 'Openssl Signature'
+++

# Digital Signature

Digital signature is used for verify the identity for who hold the private key.

Private key & Raw input -> signature

Signature & public key -> Raw input

So that who hold the public key can verify the identity of other side by the signature.

## Key Pair

We should generate the key pair first. I use rsa algorithm here.

```sh
openssl genpkey -algorithm rsa -out rsa.pri

# extract the public key from private key file
openssl rsa -in rsa.pri -out rsa.pub -pubout
```

## Sign

Generate random data for sign first

```sh
openssl rand -out data.hex -hex 16
```

Sign with private key

```sh
openssl pkeyutl -sign -inkey rsa.pri -in data.hex -out data.sig
```

## Verify

Then we verify with public key and original data

```sh
openssl pkeyutl -verify -sigfile data.sig -inkey rsa.pub -pubin -in data.hex
# Signature Verified Successfully
```

If this signature match original file, we will see verify successfully
