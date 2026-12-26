# Day 13 – Cryptography Basics

**Date:** 2026-12-26
**Roadmap:** 30-Day Cybersecurity Roadmap
**Progress:** _To be updated (Completed / In Progress)_
**Time Spent:** _To be filled in_

---

## 1. Today's Learning Objective

Understand how cryptography keeps data private, shows when it has been changed, and proves who sent it, without needing the maths behind it.

**Topics studied:**

- Encoding vs hashing vs encryption
- Hashing and how passwords should be stored
- Symmetric and asymmetric encryption
- Digital signatures
- Certificates and certificate authorities (PKI)
- How HTTPS (TLS) puts it all together
- Weak and outdated cryptography

---

## 2. Encoding, Hashing and Encryption

These three are easy to mix up:

| | Encoding | Hashing | Encryption |
|---|---|---|---|
| **Purpose** | Change the format of data | Make a fingerprint of data | Keep data secret |
| **Can it be reversed?** | Yes, by anyone | No, it's one-way | Yes, but only with the right key |
| **Needs a key?** | No | No | Yes |
| **Examples** | Base64, URL encoding | SHA-256, SHA-512 | AES, RSA |
| **Part of the CIA triad** | None | Integrity | Confidentiality |

> **Base64 is not encryption.** Anyone can decode it. That's why analysts decode `powershell -enc` commands (Day 10) to see what they really do.

---

## 3. Hashing

A **hash function** turns any amount of data into a fixed-length value.

A good hash function:

- always gives the same output for the same input
- changes completely if even one character changes (tested in Day 12)
- can't be turned back into the original data
- makes it practically impossible to find two inputs with the same hash (a **collision**)

| Algorithm | Output size | Safe for security today? |
|---|---|---|
| **MD5** | 128 bits | No, collisions are easy to create |
| **SHA-1** | 160 bits | No, collisions have been shown in practice |
| **SHA-256** | 256 bits | Yes |
| **SHA-512** | 512 bits | Yes |
| **SHA-3** | Several sizes | Yes |

MD5 and SHA-1 still appear in malware reports as **file identifiers**, but SHA-256 is the better choice.

### Storing passwords

Websites should never store passwords as plain text, or even as a simple SHA-256 hash, because attackers can try billions of guesses very quickly.

| Protection | What it does |
|---|---|
| **Salt** | Random data added to each password, so two people with the same password get different hashes. It also defeats ready-made **rainbow tables** |
| **Slow hashing** | Algorithms such as **Argon2**, **bcrypt**, **scrypt** and **yescrypt** are slow on purpose, which makes guessing expensive |

> In Day 08, `/etc/shadow` used `$y$`, which means yescrypt: a slow, salted password hash.

---

## 4. Symmetric vs Asymmetric Encryption

| | Symmetric | Asymmetric |
|---|---|---|
| **Keys** | One shared secret key | A pair: a **public** key and a **private** key |
| **Speed** | Fast | Much slower |
| **Good for** | Large amounts of data: files, disks, network traffic | Agreeing on keys, digital signatures |
| **Main problem** | Sharing the key safely | Slow, and you must be sure whose public key it is |
| **Examples** | AES, ChaCha20 | RSA, elliptic curve (ECC) |

**Symmetric** is like a door where everyone uses a copy of the same key.

**Asymmetric** is like a letterbox: anyone can post a letter using the public slot, but only the owner's private key opens it.

### Which key does what?

| Goal | The sender uses | The receiver uses |
|---|---|---|
| **Keep a message secret** | The receiver's **public** key | Their own **private** key |
| **Prove who sent it** (signature) | Their own **private** key | The sender's **public** key |

> The private key must never be shared. Anyone who has it can read the messages or pretend to be the owner.

In practice, systems use **both**: asymmetric cryptography to agree on a key, then fast symmetric encryption for the data.

---

## 5. Digital Signatures

A **digital signature** shows that data came from the owner of a private key and hasn't been changed since.

1. The sender hashes the message.
2. The sender signs the hash with their **private** key.
3. The receiver checks the signature with the sender's **public** key.
4. If the message was changed, the check fails.

| It provides | Meaning |
|---|---|
| **Integrity** | The data wasn't changed |
| **Authenticity** | It came from the owner of the key |
| **Non-repudiation** | The signer can't easily deny signing it |

A signature does **not** hide the message. Examples include signed Windows programs, software updates and signed Git commits.

---

## 6. Certificates and PKI

A **certificate** links a public key to a name, such as `github.com`. It answers the question "is this really the right public key?"

| Term | Meaning |
|---|---|
| **CA (Certificate Authority)** | A trusted organisation that issues certificates |
| **Root CA** | The top of the chain. Its certificate is already trusted by the operating system or browser |
| **Intermediate CA** | Issues certificates on behalf of the root |
| **Chain of trust** | Website certificate → intermediate CA → root CA |
| **PKI** | Public Key Infrastructure: the whole system of CAs, certificates and rules |
| **Self-signed certificate** | Signed by its own key, not by a CA, so browsers show a warning |
| **Revocation** | Cancelling a certificate before it expires, e.g. after its key is stolen |

A browser checks that the certificate **matches the website name**, **hasn't expired**, and **leads to a trusted root CA**.

> The padlock means the connection is encrypted. It does **not** mean the website is honest. Phishing sites can have valid certificates too.

---

## 7. How HTTPS (TLS) Works

HTTPS is HTTP inside **TLS**. A simplified TLS 1.3 handshake:

| Step | What happens |
|---|---|
| 1. **Client Hello** | My browser says which TLS versions and ciphers it supports and sends its half of a key exchange |
| 2. **Server Hello** | The server picks the settings and sends its half |
| 3. **Certificate** | The server sends its certificate and a signature to prove it owns the matching private key |
| 4. **Shared key** | Both sides work out the same symmetric key without ever sending it |
| 5. **Encrypted data** | The website's data is protected with fast symmetric encryption |

This happens after the TCP handshake from Day 05. The keys are temporary, so stealing the server's private key later doesn't unlock old recordings. This is called **forward secrecy**.

| Version | Status |
|---|---|
| SSL 2.0 / 3.0 | Broken, don't use |
| TLS 1.0 / 1.1 | Outdated, should be turned off |
| TLS 1.2 | Still fine when set up well |
| TLS 1.3 | The newest version and the best choice |

---

## 8. Why This Matters for a SOC Analyst

| Situation | How cryptography knowledge helps |
|---|---|
| **A suspicious file** | Look up its SHA-256 hash on VirusTotal without uploading the file |
| **A Base64 command** | Decode it to see what it does |
| **Encrypted traffic** | The content is hidden, but the IP address, amount of data, timing and often the site name are still visible |
| **A strange certificate** | Self-signed, very new or mismatched certificates can be a clue, but aren't proof on their own |
| **An unsigned program** | A missing or invalid signature on a "Microsoft" file is worth checking |
| **A stolen password database** | How the passwords were hashed shows how urgent the resets are |
| **Ransomware** | It often uses strong encryption, so backups matter more than hoping to crack it |

> Don't upload private or company files to public scanning sites. Searching by hash is safer because the file itself isn't shared.

---

## 9. Practical Activities

These run in **Windows PowerShell** and don't change any settings.

**Exercise 1: Base64 is not encryption**

```powershell
$encoded = [Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes("Hello SOC"))
$encoded
[Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($encoded))
```

**Exercise 2: sign a message, then change it**

```powershell
$rsa  = [Security.Cryptography.RSA]::Create(2048)
$hash = [Security.Cryptography.HashAlgorithmName]::SHA256
$pad  = [Security.Cryptography.RSASignaturePadding]::Pkcs1
$msg  = [Text.Encoding]::UTF8.GetBytes("Pay 10 pounds")
$fake = [Text.Encoding]::UTF8.GetBytes("Pay 99 pounds")
$sig  = $rsa.SignData($msg, $hash, $pad)
$rsa.VerifyData($msg, $sig, $hash, $pad)
$rsa.VerifyData($fake, $sig, $hash, $pad)
```

The first check should be `True` and the second `False`.

**Exercise 3: look at a website's certificate**

```powershell
$tcp = New-Object Net.Sockets.TcpClient('github.com', 443)
$ssl = New-Object Net.Security.SslStream($tcp.GetStream())
$ssl.AuthenticateAsClient('github.com')
$cert = [Security.Cryptography.X509Certificates.X509Certificate2]$ssl.RemoteCertificate
$cert | Format-List Subject, Issuer, NotBefore, NotAfter
$ssl.SslProtocol
$ssl.Dispose(); $tcp.Dispose()
```

**Exercise 4: check a program's signature**

```powershell
Get-AuthenticodeSignature C:\Windows\explorer.exe | Format-List Status, StatusMessage
```

---

## 10. Practical Observations

> Results from running the exercises on my Windows PC on 2026-12-26.

- "Hello SOC" in Base64: `SGVsbG8gU09D`, and it decoded straight back without any key.
- Signature check on the original message: `True`.
- Signature check on the changed message: `False`, so changing the amount broke the signature.
- Who issued GitHub's certificate, and when it expires: Sectigo, and it expires on 28 January 2027. It's only valid for about 90 days.
- TLS version used: TLS 1.3.
- Signature status of `explorer.exe`: Valid.

> Never put private keys, real passwords or password hashes in this repo.

---

## 11. Knowledge Check

1. What's the difference between hashing and encryption?
   - _My answer:_ Hashing is one-way, while encryption can be undone with the right key.
2. Is Base64 a type of encryption?
   - _My answer:_ No, it's just encoding, so anyone can turn it back.
3. What's the main difference between symmetric and asymmetric encryption?
   - _My answer:_ Symmetric uses one shared key; asymmetric uses a public and a private key.
4. Why shouldn't MD5 be used for security?
   - _My answer:_ It's easy to make two different files with the same MD5 hash.
5. What does a salt do?
   - _My answer:_ It adds random data to each password, so the same password doesn't give the same hash.
6. Which key creates a digital signature?
   - _My answer:_ The sender's private key, and anyone can check it with the public key.
7. What does a certificate do?
   - _My answer:_ It links a public key to a name, so my browser knows it's talking to the right site.
8. Does the padlock mean a website is safe?
   - _My answer:_ No, it only means the connection is encrypted. A phishing site can have one too.

---

## 12. What I Learned

1. Encoding, hashing and encryption do three different jobs, and mixing them up can lead to bad security.
2. HTTPS uses asymmetric cryptography to agree on a key, then symmetric encryption because it's much faster.
3. Hashes, signatures and certificates are useful clues in an investigation, but one clue alone doesn't prove something is safe or malicious.

---

## 13. Challenges Faced

_To be filled in: anything that was confusing about hashing, encryption, signatures or certificates._

---

## 14. Tomorrow's Goal

**Day 14 — Web Basics and the OWASP Top 10** _(suggested)_: HTTP requests, status codes, cookies and the most common web security risks.
