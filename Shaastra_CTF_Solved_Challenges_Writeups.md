# Shaastra CTF — Solved Challenges and Technical Write-ups

**Author:** Shuvo Paul (DigitalSherlock)  
**Date:** 18 December 2026  
**Focus:** Digital forensics, cryptography, reverse engineering and OSINT

## Overview

This collection documents six challenges analysed during the Shaastra CTF. Each entry explains the evidence, the reasoning behind the solution, the recovered flag and the verification result. The write-ups describe competition-provided artifacts and a fictional, explicitly scoped OSINT scenario; they are intended for educational and portfolio use.

## Recovered flags at a glance

| # | Challenge | Category | Flag | Verification |
|---|---|---|---|---|
| 1 | Git History (descriptive title) | Forensics / Git | `Shaastra{m@ster_!n_g1t_commit}` | Three fragments recovered from supplied repository |
| 2 | Time Capsule | Cryptography | `Shaastra{time.is.not.a.secret.key.2b9f}` | Readable plaintext recovered |
| 3 | Constant Time | Cryptography | `Shaastra{no.inverse.no.nonlinearity.no.secret.a6d3}` | Known ciphertext reproduced; vault decrypted |
| 4 | Quorum | Cryptography | `Shaastra{never.zero.is.never.random.c58e}` | AES-GCM authentication verified |
| 5 | Torsion | Misc / Reverse Engineering | `Shaastra{s3lf_r3wr1t1ng_0pc0d3s}` | Unmodified checker returned Correct! |
| 6 | Judgment Day | OSINT | `Shaastra{end.of.the.world.secret}` | Decrypted plaintext; HMAC authentication verified |

> The verification column refers to evidence recovered and checks performed during analysis. Acceptance by the competition submission portal was not independently observed. The names of the first four challenges are descriptive labels based on their supplied artifacts.

---

## 1. Git History — Recovering Deleted Evidence

**Category:** Digital Forensics / Git  
**Provided artifact:** `small_folder.zip`  
**Primary tools:** Git, archive extraction, static text inspection

### Challenge overview

A ZIP archive contains a small Git repository. Its current working tree does not reveal the complete flag, but the repository preserves earlier revisions and commit metadata.

### Investigation

The archive was extracted and found to contain the `.git` directory. This established that it was possible to examine historical file content, rather than treating the current version as the only available evidence.

The repository contained eleven commits and two branches. Historical inspection revealed that the flag had been divided into three separate pieces; some were removed from later versions.

| Fragment | Value | Evidence |
|---|---|---|
| First | `Shaastra{m@` | Historical content of `msg.txt`, commit `9033644` |
| Second | `ster_!n` | Author metadata of commit `5f1fc36` |
| Third | `_g1t_commit}` | Content of `flag.txt`, commit `f1d52f5` |

The key insight was that commit author metadata is evidence too. The commit that mentioned the second fragment did not contain its value in the ordinary message file; the author name supplied the missing characters.

The fragments were assembled in their indicated order.

### Flag

```text
Shaastra{m@ster_!n_g1t_commit}
```

### Verification and lessons

All three components were recovered directly from the supplied repository. The assembled string matches the expected flag syntax. This challenge demonstrates the forensic importance of version-control history and why deleting sensitive text from the current revision alone is not sufficient to remove it from historical records.

---

## 2. Time Capsule — Predictable Cryptographic Key Material

**Category:** Cryptography  
**Provided artifact:** `c1_time_capsule.zip`  
**Primary tools:** Python, source-code review, cryptographic analysis

### Challenge overview

The challenge simulates a sealed digital time capsule. Its author describes the moment it was created, but the protected message is stored as ciphertext.

The archive included:

| File | Role |
|---|---|
| `note.txt` | Narrative containing the sealing date, approximate local time and location |
| `capsule.py` | Implementation of the encryption procedure |
| `capsule.bin` | IV followed by encrypted data |

### Investigation

The source revealed AES-128 in CBC mode with a key derived from the sealing timestamp using SHA-256. Although AES is a strong cipher, the security of this implementation depended on the unpredictability of its key material.

The note provided a narrow time window and identified Chennai as the relevant location, making Indian Standard Time the appropriate interpretation. The timestamp had millisecond precision, but the disclosed minute substantially reduced the uncertainty associated with it.

Local analysis recovered a readable prize message from the supplied ciphertext. The decrypted text included a complete flag in the required format.

### Flag

```text
Shaastra{time.is.not.a.secret.key.2b9f}
```

### Verification and lessons

The result was verified against the decrypted message in the archive. This challenge is an illustration of weak key generation rather than a fundamental break of AES.

**Security takeaway:** Encryption keys should be produced from cryptographically secure randomness, or appropriately derived from strong secrets using a standard password-based key derivation function. Timestamps are public or predictable information, not substitutes for secret key material.

---

## 3. Constant Time — Removing Nonlinearity from AES

**Category:** Cryptography  
**Provided artifact:** `c2_constant_time.zip`  
**Primary tools:** Python, source-code review, finite-field mathematics

### Challenge overview

A custom AES-like implementation claims to eliminate timing leakage by replacing its substitution-box lookup with bitwise operations. In attempting to simplify the implementation, its developer removes a mathematically essential operation.

The supplied archive contained:

| File | Role |
|---|---|
| `ctaes.py` | Modified AES implementation |
| `memo.txt` | Known plaintext |
| `memo.txt.enc` | Encrypted memo |
| `vault.txt.enc` | Encrypted prize vault |

### Investigation

The standard AES S-box uses multiplicative inversion over a finite field followed by an affine transformation. The modified code retained the affine part but omitted the inversion step.

This altered the cipher's fundamental security properties. The nonlinear substitution step is essential to AES; removing it leaves an affine structure. The provided memo and its corresponding ciphertext supplied evidence about the modified transformation.

Analysis of the toy cipher's mathematical structure allowed the original key to be recovered from the challenge artifacts. The encrypted memo was reproduced in full using the recovered key, and the same key successfully decrypted the vault.

### Flag

```text
Shaastra{no.inverse.no.nonlinearity.no.secret.a6d3}
```

### Verification and lessons

Two independent checks supported the result: the recovered key reproduced the known ciphertext, and the decrypted vault contained a correctly formatted flag.

**Security takeaway:** Constant-time implementation techniques must preserve the underlying algorithm. Removing cryptographic operations for performance can invalidate a cipher's security assumptions. Use established implementations rather than modified home-grown cryptography.

---

## 4. Quorum — A Bias in Secret Sharing

**Category:** Cryptography  
**Provided artifact:** `c3_quorum.zip`  
**Primary tools:** Python, CSV analysis, finite-field arithmetic

### Challenge overview

The vault key is protected by a three-of-five Shamir secret-sharing scheme. Shares are refreshed every hour in an attempt to reduce the usefulness of old shares. However, the vault key stays constant between refreshes.

The archive contained:

| File | Role |
|---|---|
| `quorum.py` | Secret-sharing and vault implementation |
| `shares_meera.csv` | Historical shares from one custodian |
| `shares_kabir.csv` | Historical shares from a second custodian |
| `vault.enc` | Authenticated encrypted vault |

### Investigation

The implementation shares the 32-byte vault key over GF(2^8), treating each key byte independently. The expected threshold is three custodians, but only two custodians' records were available.

Source review identified a sampling bias. The random polynomial coefficients were intentionally prevented from being zero. That restriction deviated from uniform random coefficient sampling over the full finite field.

Because the secret remained constant across many independently refreshed sets of shares, the historical records provided statistical evidence about the shared key. Comparison of the two CSV files revealed 1,080 matched hourly share pairs.

Analysis of this repeated bias narrowed the possibilities for each byte until the challenge key could be determined. The final result was checked by decrypting the authenticated vault.

### Flag

```text
Shaastra{never.zero.is.never.random.c58e}
```

### Verification and lessons

The AES-256-GCM authentication tag verified successfully, strongly confirming the recovered plaintext and key within the supplied challenge.

**Security takeaway:** Cryptographic randomness must follow the distribution required by the protocol. Seemingly harmless changes that exclude values can introduce bias. For Shamir secret sharing, use a well-reviewed implementation and correctly specified coefficient sampling rather than ad hoc security modifications.

---

## 5. Torsion — Reversing a Self-Modifying Befunge Program

**Category:** Miscellaneous / Reverse Engineering  
**Provided artifact:** `torsion.zip`  
**Primary tools:** Python, reference interpreter, execution tracing, modular arithmetic

### Challenge overview

The challenge provides a flag checker written in Befunge-93, an esoteric language in which instructions run across a two-dimensional grid rather than along a conventional linear control flow. The grid is toroidal: the instruction pointer wraps around the edges.

The archive contained:

- `README.md` — challenge description.
- `torsion.bf` — Befunge flag checker.
- `befunge.py` — reference interpreter implementing the challenge's semantics.

### Investigation

Review of the supplied interpreter established how the program reads input, moves on its 80-by-25 grid, manipulates a stack and modifies grid cells.

The checker stores a 32-byte candidate input and performs 128 transformation iterations. Its unusual feature is that earlier computations can change later instructions, so the transformation is not a simple fixed instruction sequence.

Tracing the checker revealed the embedded target array and the program's use of modular arithmetic. The relevant transformation state was reconstructed, and the mathematical operations were analysed in reverse to obtain a candidate plaintext.

The final candidate was then passed to the original reference interpreter without modifying the checker.

### Flag

```text
Shaastra{s3lf_r3wr1t1ng_0pc0d3s}
```

### Verification

Running the original checker with the recovered candidate returned:

```text
Correct!
```

This confirms that the result satisfies the program's original validation logic, rather than merely forcing its success message.

**Security takeaway:** Self-modifying code and unusual control flow can make reverse engineering more difficult, but obfuscation is not equivalent to secure cryptographic protection. Interpreters, state tracing and mathematical reasoning are valuable tools for understanding such programs.

---

## 6. Judgment Day — Investigating a Fictional Technical Portfolio

**Category:** OSINT  
**Provided artifact:** `resume.pdf`  
**Primary tools:** PDF text extraction, public repository inspection, cryptographic validation

### Challenge overview

A fictional résumé describes a software engineer, Dave Synthmort, who claims involvement with an undisclosed project called TECHCOM. The challenge explicitly restricts investigation to the attached document and linked fictional accounts, and prohibits contacting people or opening issues or pull requests.

### Investigation

The résumé provided the candidate's GitHub identity, an unusual date and a reference to TECHCOM. The public project descriptions revealed a repository named Genesis, which acknowledged TECHCOM as its former internal codename.

The project concerned autonomous agent orchestration and contained Terminator-themed references, including the concept of Judgment Day. This narrative context connected the date clues to the project's fictional secret.

Review of the competition-provided public project history revealed that its development artifacts contained an encrypted release value. The provided vault implementation described a date-based password format and a verification mechanism.

Using the challenge's narrative date clue and the supplied cryptographic design, the fictional release message was recovered and its authentication tag verified. No account was contacted and no external data was modified.

### Flag

```text
Shaastra{end.of.the.world.secret}
```

### Verification and lessons

The recovered plaintext exactly matched the flag syntax, and HMAC authentication passed.

**Security takeaway:** Information can be exposed unintentionally through public development history, even if it is no longer present in current files. Use carefully scoped repository access, secret scanning, robust secrets management and strong key derivation with private, sufficiently unpredictable inputs. Publicly discoverable dates should never be used as passwords.

---

## Skills demonstrated

- Static review of digital forensic artifacts and version-control evidence.
- Understanding of cryptographic key generation and key derivation.
- Finite-field arithmetic and analysis of custom cryptographic constructions.
- Authenticated encryption and validation of decrypted results.
- Reverse engineering of nonstandard, self-modifying programs.
- Evidence correlation across a scoped fictional OSINT investigation.
- Clear documentation of findings and verification limitations.

## Scope and limitations

Only the six flags documented above are included. The disk-image challenge, Every Clue Counts, PHP Login and ERROR 404! did not have a fully verified recovered flag in the recorded investigation, so they are not presented as solved.

This document is a retrospective educational write-up of isolated competition artifacts, not a guide to accessing live third-party systems or recovering real credentials.

**Author:** Shuvo Paul  
**Portfolio:** https://shuvopaul601.github.io/Portfolio/  
**GitHub:** https://github.com/shuvopaul601
