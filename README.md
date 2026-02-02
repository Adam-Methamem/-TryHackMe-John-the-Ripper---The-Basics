# 🛡️ TryHackMe: John the Ripper - The Basics
**A Comprehensive Guide to Password Cracking & Hash Identification**

This repository documents my journey through the [John the Ripper Room](https://tryhackme.com/room/johntheripper0) on TryHackMe. It covers the fundamental workflows for identifying, extracting, and cracking various hash types.

---

## 🚀 Key Commands Used

### 1. Cracking Standard Hashes
For most tasks, I utilized a **Wordlist Attack** using the industry-standard `rockyou
```bash
# General Syntax
john --wordlist=/usr/share/wordlists/rockyou.txt --format=[format] [hash_file]
```
## 📦 Cracking Archives (Ciphers)
Learned the 2-step process for extracting hashes from encrypted files before cracking them.

### 🗄️ ZIP Archives
```bash

#Extract Hash:
zip2john secret.zip > zip.hash
#Crack Hash:
john --wordlist=rockyou.txt zip.hash

```
### 📚 Cracking Password-Protected RAR Archives
RAR archives are created by WinRAR and use strong encryption. To crack them, we use a similar two-step process:

#### Step 1: Extraction with `rar2john`
Before cracking, we convert the RAR metadata into a hash format John understands.

```bash
rar2john [rar file] > [output file]
```
#### Step 2: The Attack
Once the hash is saved, we run the standard dictionary attack:
```bash
john --wordlist=/usr/share/wordlists/rockyou.txt rar_hash.txt
```
## 📝 Lab Highlights & Troubleshooting
### The Whirlpool Challenge (hash4.txt)
In Task 4, the hash was 128 characters long. While I initially suspected SHA-512, 
the correct algorithm was Whirlpool: 
cc5a60cc6bb...Format Flag: --format=whirlpool Password: colossal.

### 💡 Major Lesson:
Hash Length $\neq$ Specific Algorithm.
A 512-bit output (128 hex characters) can be SHA-512, Whirlpool, or several others. 
If one format doesn't crack, always try the alternatives using the --format flag!
