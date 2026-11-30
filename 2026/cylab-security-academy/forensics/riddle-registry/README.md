# CTF Writeup

**Platform:** CyLab Security Academy

**Category:** Forensics

**Difficulty:** Easy

**Date:** November 19, 2026

---

## Challenge Description

> Hi, intrepid investigator! 📄🔍 You've stumbled upon a peculiar PDF filled with what seems like nothing more than garbled nonsense. But beware! Not everything is as it appears. Amidst the chaos lies a hidden treasure—an elusive flag waiting to be uncovered. Find the PDF file here Hidden Confidential Document and uncover the flag within the metadata.

**Files/Target:**

  - confidential.pdf

---

## Recon

I read the description and the category is Forensics. I notice that I have a pdf file and noticed a keyword "metadata". Therefore, my thought is to extract the metadata in the pdf file.

---

## Tools Used

- https://exif.tools/ — To extract the metadata
- https://www.dcode.fr/cipher-identifier — To identify the type of encryption/ encoding applied to the message
- https://gchq.github.io/CyberChef/ - To decode the message

---

## Solution

1. I downloaded the pdf file
2. I uploaded it to exif.tools and after the scan, I noticed an encrypted message in the author section
3. I copied and pasted the encrypted message to dcode.fr/cipher-identified and identified the type of encryption
4. The type is Base64 so I went to CyberChef
5. Exported the "From Base64" to recipe
6. Copied and pasted the encrypted message
7. Viola! I got the flag

```bash
# No commands/ scripts used
```

---

## Flag

```
academy{puzzl3d_m3tadata_f0und!_3cc7cea9}
```

---
## Takeaways

- I learned the process on getting the flag: extract, indentify, then decode
- I want to focus on my accuracy and efficiency while writing a writeup when solving a challenge

---

## References

- Link