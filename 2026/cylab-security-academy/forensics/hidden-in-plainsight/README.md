# CTF Writeup

**Platform:** CyLab Security Academy

**Category:** Forensics

**Difficulty:** Easy

**Date:** November 29, 2026

---

## Challenge Description

> You’re given a seemingly ordinary JPG image. Something is tucked away out of sight inside the file. Your task is to discover the hidden payload and extract the flag. Download the jpg image here.

**Files/Target:**

- img.jpg

---

## Recon

I read the description and the category is Forensics. I notice that a jpg file is given and the hint says to extract metadata. Therefore, my thought is to extract the metadata in the jpg file.

---

## Tools Used

- https://exif.tools/ — To extract the metadata
- https://www.dcode.fr/cipher-identifier — To identify the type of encryption/ encoding applied to the message
- https://gchq.github.io/CyberChef/ - To decode the message
- https://www.boxentriq.com/steganography/steghide-extractor - To extract the steghide

---

## Solution

1. I downloaded the jpg file
2. I uploaded it to exif.tools and after the scan, I noticed an encrypted message in the comment section
3. I copied and pasted the encrypted message to dcode.fr/cipher-identified and identified the type of encryption
4. The type is Base64 so I went to CyberChef
5. Exported the "From Base64" to recipe
6. The output is "steghide:cEF6endvcmQ=" so I got stuck a bit
7. The "cEF6endvcmQ=" seems encrypted so I repeated step 3 and 4, and got "pAzzword"
8. I got stuck a bit. Then, I search for steghide extractor
9. Uploaded the file and tried "steghide:pAzzword" as passphrase but it failed
10. I tried "pAzzword" as passphrase and it worked
11. Viola! I got the flag

```bash
# No commands/ scripts used
```

---

## Flag

```
academy{h1dd3n_1n_1m4g3_d0c4a4e2}
```

---
## Takeaways

- It's fun and I got stuck a bit. Overall, it's a good challenge

---

## References

- No references used