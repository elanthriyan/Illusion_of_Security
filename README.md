# Analyze and Break a Correct Implementation

Welcome to the challenge pack.

Your objective is to analyze two seemingly secure implementations and uncover what went wrong. Each challenge hides the same flag behind multiple layers of obfuscation, steganography, and cryptography.

---

## Files Provided

```
challenge1.png
challenge2.wav
```

No additional files are required.

---

## Challenge 1 — Perfect Pixels

A mysterious image appears to contain nothing useful at first glance.

Your task is to determine:

* Whether the image contains hidden data
* What information can be extracted from it
* Whether the encryption method used is actually secure
* How to recover the hidden flag

### Hints

* The image is encrypted. Or is it?
* Something is hidden inside the noise itself.
* Read hidden information carefully.
* Not all AES modes are equal.
* Patterns often reveal secrets.

---

## Challenge 2 — Silent Noise

An audio file contains what sounds like meaningless noise.

Your task is to determine:

* Whether the audio contains hidden information
* How the hidden data was protected
* Whether the randomness used is truly random
* How to recover the hidden flag

### Hints

* The audio hides more than you can hear.
* The encryption is claimed to be unbreakable.
* Files have a birthday.
* Computers remember timestamps.
* Random is not always random.

---

## Rules

* Solve the challenges using analysis and investigation.
* Any standard forensic, steganography, cryptography, reverse-engineering, or scripting tools may be used.
* Brute force is not required.
* The challenge is designed to reward careful observation.

---

## Goal

Recover the flag hidden within the challenge files.

Format:

```
CTF{...}
```

Good luck, and remember:

> Correct implementations can still hide incorrect assumptions.
