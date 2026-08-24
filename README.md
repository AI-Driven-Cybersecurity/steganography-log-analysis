# Steganography & AI-Powered Log Analysis

Hands-on exploration of hiding/extracting data inside images, pulling GPS coordinates from EXIF metadata, running automated steganalysis, and using AI to triage authentication logs and a 10,000-line Apache access log for suspicious activity.

## 📌 Overview

This project covers two connected areas of security work:

- **Steganography** — hiding and detecting secret data inside media files
- **Log analysis** — finding suspicious patterns inside system and web server logs, with an AI assistant helping triage the data

## 🧵 What's Inside

### 1. Extracting a hidden message with Steghide

`steghide` is a classic LSB (Least Significant Bit) steganography tool. Extraction:

```bash
steghide extract -sf mons.jpg
Enter passphrase:
wrote extracted data to "secret.txt".

cat secret.txt
Every secure system is just undiscovered weak logic.
```

![Steghide extraction result](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/dkx8eli3x1lrourbgg4f.jpg)

### 2. Pulling GPS coordinates from EXIF metadata

```bash
exiftool picture.jpg
```

```
GPS Latitude    : 25 deg 43' 56.97" N
GPS Longitude   : 89 deg 15' 22.66" E
GPS Position    : 25 deg 43' 56.97" N, 89 deg 15' 22.66" E
```

![EXIF metadata output](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/wc26nyn6ap3iv7ihf17t.jpg)
![GPS fields in EXIF data](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/gw3e4r04apm5j5yzufny.jpg)

### 3. AI-assisted steganalysis with Aperi'Solve

Ran the same image through an automated steganalysis pipeline (bit-plane decomposition, `steghide`, `outguess`, `jsteg`, `jpseek`, metadata inspection) instead of testing each tool manually.

- **Decomposer / bit-plane analysis** — ran successfully
- **Steghide module** — flagged **Success**, independently extracted the same `secret.txt`
- **Jsteg / Outguess** — correctly reported no hidden data (wrong technique for this file)

![Aperi'Solve decomposer output](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/vl16k7eqq8cqbs4vmv8m.jpg)
![Aperi'Solve file analysis](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/mevwome9927z4ccc7me7.jpg)
![Aperi'Solve Steghide success](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/gqfw7v7b4pbi7pvxiiaq.jpg)
![Aperi'Solve additional modules](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/l6olvpa7v0xy7kxd1ij9.jpg)

### 4. Log analysis fundamentals + Windows incident investigation

Worked through hands-on labs covering logging fundamentals and a simulated Windows breach investigation — tracing an attacker's foothold, a malicious scheduled task, credential dumping via Mimikatz, the external C2 IP, a webshell dropped through a vulnerable upload endpoint, and DNS poisoning.

![Log fundamentals lab](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/mi0jbizyyngdc80yig0k.jpg)
![Windows investigation lab](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/iiyt4tumrbs6qmqv1zpx.jpg)
![Windows investigation findings](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/ajs49mpwzjoeo9dyq8n7.jpg)
![Windows investigation answers](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/4bxiug531l92kn8ydna5.jpg)

### 5. Building a timeline from system logs

```bash
sudo journalctl --since "2026-08-08" | grep -Ei "failed|failure|authentication|invalid|sudo|session opened|session closed" | tail -100
```

![journalctl filtered output](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/jd150aulm1zthj4nzcfl.jpg)

| Time | Observed Event | Analysis |
|---|---|---|
| 01:08:45 | Password check failed for user | Authentication anomaly detected |
| 01:08:45 | PAM reported authentication failure | Confirms the failed authentication |
| 01:08:49 | setuid operation failed | Permission-related system error |
| 01:09:01 | Root CRON session opened and closed | Routine automated activity |
| 01:09:34 | User executed a command via sudo | Administrative activity |
| 01:11:37 | User accessed apt history log via sudo | Related to investigation |
| 01:12:41 | User ran journalctl via sudo | Related to investigation |

> A failed login + a setuid error doesn't automatically mean "attacker." Classified as anomalous and worth a second look, not confirmed malicious.

### 6. AI-assisted triage of a 10,000-line Apache access log

Uploaded a public sample Apache access log (10,000 entries) to an AI assistant and asked it to flag anomalies.

![AI log analysis prompt](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/3e749qrtq2ghm88i5lb0.jpg)

Findings:

- **Coordinated CMS admin-panel scanning** — repeated hits on `/wp-login.php` and `/administrator/index.php` from multiple IPs with blank User-Agents
- **A vulnerability scan** targeting the FCKeditor file-upload exploit
- **Repeated failed requests** from an automated client pointing at a missing file — a misconfiguration, not an attack

All suspicious requests returned 403/404 — no successful compromise.

## ✅ How to Verify

1. `sudo apt install steghide` → `steghide extract -sf <image>`
2. `sudo apt install libimage-exiftool-perl` → `exiftool <image>` and check GPS fields
3. Upload any image to Aperi'Solve and check module results
4. Adjust the `journalctl` filter to your own system's date/pattern
5. Upload any public access log to an AI assistant and cross-check its flags with a manual `grep`

## ⚠️ Common Mistakes

| Mistake | Why It's a Problem | Better Approach |
|---|---|---|
| Assuming a failed login = an attack | Typos and session glitches happen constantly | Cross-reference multiple log sources first |
| Only running one steganalysis tool | Different techniques need different detectors | Run a multi-tool pipeline |
| Ignoring EXIF metadata before sharing | Leaks precise GPS location unintentionally | Strip metadata with `exiftool -all=` |
| Treating every AI flag as confirmed | Automated flags are a starting point | Validate against raw log evidence |
| Skipping a proper timeline | Isolated log lines lack context | Lay events out chronologically |

## 🛠️ Tools Used

`steghide` · `exiftool` · Aperi'Solve · `journalctl` · AI-assisted log triage

---

## 🌐 Connect With Me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?logo=linkedin)](https://www.linkedin.com/in/almahmudkhalif/)
[![Dev.to](https://img.shields.io/badge/Dev.to-Articles-black?logo=devdotto)](https://dev.to/almahmudkhalif/)
