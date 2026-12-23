# Digital Forensics USB Investigation

A hands-on digital forensics lab investigating a simulated unauthorized file transfer on a virtual USB filesystem using The Sleuth Kit and Autopsy. The investigation demonstrates evidence preservation, deleted-file recovery, filesystem metadata analysis, timeline reconstruction, and cryptographic integrity verification.

## Case summary

| Field | Details |
| --- | --- |
| Case ID | CyberLab_USB_001 |
| Investigator | HKP |
| Date | December 23, 2026 |
| Scenario | Simulated internal report copied to a USB device; transfer note deleted |
| Evidence source | Synthetic 32 MiB FAT16 filesystem image |
| Environment | Kali Linux 2026.4 in VirtualBox |
| Tools | The Sleuth Kit (fls, icat, istat, mactime), Autopsy Forensic Browser 2.24, SHA-256 |
| Outcome | Deleted 62-byte file recovered and its original content hash verified |

This exercise uses laboratory-created fictional files and a purpose-built image. No physical USB device, real sensitive document, or actual security incident is involved.

## Investigation workflow

```mermaid
flowchart LR
    A["Simulated FAT16 evidence"] --> B["SHA-256 baseline"]
    B --> C["Verified working copy"]
    C --> D["Deleted-file discovery"]
    D --> E["Content recovery and verification"]
    C --> F["Metadata and UTC timeline"]
    C --> G["Autopsy case review"]
    E --> H["Findings and final integrity checks"]
    F --> H
    G --> H
```

### 1. Prepare and preserve evidence

A FAT16 image was generated, mounted temporarily, populated with three synthetic files, and unmounted after the transfer note was intentionally deleted. The image was hashed with SHA-256, duplicated into a working copy, and both image files were made non-writable before analysis.

![Original and working image hashes](04-evidence-preservation.png)

### 2. Discover and recover deleted evidence

Two allocated files and one deleted user file were identified using `fls`. The deleted entry appeared as `_RANSFER.TXT` at metadata address 6.

```bash
fls -r working.img
fls -d working.img
icat -r working.img 6 > recovered-transfer.txt
```

The recovered file contained the fictional transfer note. Its SHA-256 digest matched the hash calculated before deletion, and the automatic check returned `recovered-transfer.txt: OK`.

![Deleted-file recovery and SHA-256 match](06-recovery-hash-verification.png)

### 3. Examine metadata and reconstruct the timeline

The metadata record identified the file as not allocated, with a logical size of 62 bytes and first listed sector 176. The activity log was also extracted. A filesystem timeline was generated using `fls` and `mactime`, with UTC interpretation selected after comparing the displayed FAT timestamps to the offset-bearing simulated log.

| Time (UTC) | Observation |
| --- | --- |
| 10:21:17 | Internal report creation timestamp |
| 10:21:19 | Simulated activity log creation timestamp and stated transfer time |
| 10:21:21 | Transfer note creation timestamp |

![UTC timeline output](08-utc-timeline.png)

### 4. Corroborate with Autopsy

An Autopsy case was created and populated with a copy of the verified working image. The graphical file analysis interface showed the deleted entry in red and recovered its ASCII content. Autopsy is a graphical interface to The Sleuth Kit, so this is a second review of the evidence, not an independent forensic engine.

![Autopsy Deleted File Recovery Mode](14-autopsy-deleted-file.png)

### 5. Verify evidence after analysis

The original, working copy, and Autopsy's imported image all displayed the same SHA-256 digest at the end of the exercise. The original's stored checksum also passed verification.

![Final original, working and imported image checks](15-final-integrity-check.png)

## Results

| Validation | Observed result |
| --- | --- |
| Original and working image integrity | SHA-256 match |
| Deleted file detection | Metadata 6, not allocated |
| Recovered content | 62 bytes |
| Recovered file integrity | Original SHA-256 match; automatic check passed |
| Timeline reconstruction | Report, log and note timestamps correlated in UTC |
| Autopsy review | Deleted-file content displayed |
| Post-investigation image integrity | All three image hashes match |

## Project files

- [Investigation report](investigation-report.md) - case findings, forensic reasoning, limitations, and evidence preservation.
- [Reproduction procedure](reproduction-steps.md) - commands and Autopsy workflow.
- [Evidence inventory](evidence-inventory.csv) - documented files and metadata records.
- [Timeline](timeline-summary.csv) - selected, screenshot-transcribed events and timestamps.
- [Hash verification record](hash-verification.csv) - observed image and file digests.
- [Recovered text transcript](recovered-transfer-transcript.txt) - reconstructed from the displayed recovered content; its SHA-256 matches the lab result.

All images are cropped actual lab screenshots. The raw disk image, native Autopsy case, and original CSV timeline export remain in the Kali VM; the repository contains documented results and verified transcript rather than claiming to contain those original artifacts.

## Skills demonstrated

Digital evidence preservation | File recovery | FAT filesystem examination | SHA-256 verification | Metadata analysis | Timeline reconstruction | Autopsy case management | Forensic reporting

