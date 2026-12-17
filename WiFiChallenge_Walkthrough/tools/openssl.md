# openssl

## Basic information

- **Download/installation URL:** https://www.openssl.org/
- **Description:** Cryptography tool that allows generating keys, creating and signing certificates, and verifying the chains of trust between certificates and signatures.

---

## Main parameters

Parameters with their corresponding description:

```
genrsa
Generates an RSA private key.

x509
Specifies the type of certificates to operate with, in this case X.509. In this case we use them to sign the CSR with the CA and generate the final certificate.

verify
Verifies the validity of a certificate against a CA.

-out <file>
Specifies the output file that will be generated.

-in <file>
Specifies the input file whose data will be processed.
```

---

## Usage examples

In challenge 26:
```
openssl x509 -days 730 -extfile client.ext -CA ca.crt -CAkey ca.key -CAserial ca.serial -in client.rogue.csr -req -out client.rogue.crt
```

---
