# Week 3 — Password Cracking & Recovery

**Networkwalks Cybersecurity Internship | Batch B084**  
**Intern:** Fuad Ahmed  
**Modules:** W3-PM1 and W3-PM2  
**Date:** 8 December 2026

## 1. Project overview

This project demonstrates password recovery on two password-protected PDF training files supplied by Networkwalks Academy. The objective is to understand dictionary-based password recovery, PDF password-verification data, and the importance of strong passwords.

Both essential Week 3 modules were completed. The optional modules are outside the scope of this repository. All testing was restricted to the supplied educational files.

## 2. Tools and environment

| Tool | Purpose |
| --- | --- |
| VMware Workstation Pro | Virtual lab environment |
| Kali Linux | Platform for W3-PM1 |
| John the Ripper (JTR) | Password recovery engine |
| Johnny | Graphical interface for John the Ripper |
| PDF2John | Extraction of PDF password-verification data |
| RockYou wordlist | Dictionary used in the authorized lab |
| Networkwalks Hash Calculator | Browser-based PDF hash extraction |
| Networkwalks Password Cracker | Browser-based dictionary recovery |
| PDF reader | Verification of successful document access |

## 3. W3-PM1 — Password Cracking with JTR

**Training file:** `My Locked PDF1.pdf`

### 3.1 Environment preparation

I reused my Kali Linux virtual machine from Week 1. John the Ripper and PDF2John were already installed. I installed Johnny and verified that all three tools were available.

![Tool installation verification](PM1/screenshots/PM1-01-tools-installed.webp)

### 3.2 PDF hash extraction

I used PDF2John to extract the password-verification data from the supplied encrypted PDF and saved it locally in a text file. The extracted data indicated PDF encryption revision 4, version 4 and a 128-bit key length.

![PDF hash extraction](PM1/screenshots/PM1-02-hash-extraction.webp)

### 3.3 Password recovery with Johnny

I opened the extracted hash file in Johnny, selected the PDF format and configured a wordlist-based recovery session. The RockYou wordlist was decompressed locally and used for the assigned exercise.

![Johnny interface](PM1/screenshots/PM1-03-johnny-interface.webp)

The recovery completed successfully. Johnny displayed **100% (1/1: 1 cracked, 0 left) [format=PDF]**.

![Successful password recovery](PM1/screenshots/PM1-04-password-recovery.webp)

### 3.4 Verification and flag capture

I entered the recovered password into the original training PDF. The document opened successfully and displayed the congratulations message and flag, confirming completion of the exercise.

![Unlocked training PDF](PM1/screenshots/PM1-05-pdf-unlocked.webp)

## 4. W3-PM2 — Password Cracking with Networkwalks Tools

**Training file:** `My Locked PDF1 (for NW Tools Lab WK3-PM2).pdf`

### 4.1 PDF hash extraction

I selected the PDF tab of the Networkwalks Hash Calculator and loaded the supplied training file. The tool identified it as encrypted and extracted its PDF password-verification data.

| Parameter | Observed value |
| --- | --- |
| Encryption revision | R4 |
| Encryption version | V4 |
| Key length | 128 bits |

![Networkwalks PDF hash extraction](PM2/screenshots/PM2-01-hash-extraction.webp)

### 4.2 Dictionary-based password recovery

I used the Networkwalks Password Cracker with the extracted data. The tool reported a successful match after testing 91 of its 100 dictionary entries.

![Successful dictionary recovery](PM2/screenshots/PM2-02-password-recovery.webp)

### 4.3 Verification and flag capture

I opened the original PM2 PDF using the recovered password. The congratulations page and flag confirmed successful access.

![Unlocked PM2 training PDF](PM2/screenshots/PM2-03-pdf-unlocked.webp)

## 5. Results summary

| Module | Method | Recovery result | PDF access | Flag capture |
| --- | --- | --- | --- | --- |
| W3-PM1 | JTR / Johnny | 1 of 1 recovered | Successful | Successful |
| W3-PM2 | Networkwalks browser tools | Match after 91 attempts | Successful | Successful |

## 6. Troubleshooting experience

During the PM1 exercise, Johnny's wordlist selection dialog did not display the wordlist even though it was present in the project directory. I verified its presence using the Kali terminal and used the absolute file path to configure the wordlist. The recovery subsequently completed successfully. The exact cause of the file-dialog behavior was not established.

## 7. Learning outcomes and security recommendations

- Distinguished ordinary file checksums from PDF password-verification data.
- Gained practical experience with John the Ripper, Johnny and browser-based password recovery tools.
- Understood how weak passwords can undermine the protection of encrypted documents.
- Verified recovery results by opening the original training files rather than relying solely on tool output.
- Practiced troubleshooting file selection and documenting reproducible results.

Use long, unique, randomly generated passwords or strong passphrases for confidential documents. Store them securely and use supported encryption software. Restrict access to sensitive files even when they are encrypted.

## 8. Conclusion

Both essential Week 3 modules were successfully completed using the supplied training PDFs. The exercises demonstrated the risks associated with weak passwords and the importance of responsible password security testing. No unrelated files or systems were tested.

Public evidence should omit full hashes, recovered passwords and flag values where appropriate. Original evidence is retained locally for instructor verification. The original training files and large wordlists are not redistributed in this repository.

## References

- Networkwalks — Week 3 Projects v1, W3-PM1 and W3-PM2 (provided internship guides).
- [John the Ripper](https://www.openwall.com/john/)
- [Johnny GUI](https://openwall.info/wiki/john/johnny)
- [Networkwalks Hash Calculator](https://networkwalks.com/hash-calculator/)
- [Networkwalks Password Cracker](https://networkwalks.com/password-cracker/)
