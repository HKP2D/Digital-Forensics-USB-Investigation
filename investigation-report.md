# Forensic Investigation Report

**Case:** CyberLab_USB_001  
**Investigator:** HKP  
**Date:** December 23, 2026  
**Classification:** Controlled training exercise - synthetic evidence

## 1. Objective and scope

Investigate a simulated unauthorized transfer of an internal report to a USB filesystem and recover a deleted transfer note. Establish an integrity baseline before analysis, review filesystem structures and content, reconstruct relevant timestamps, and verify the evidence again after examination.

No real security incident, employee, sensitive company information or physical USB acquisition is represented in this report. The evidence was generated specifically for this lab.

## 2. Evidence preparation and preservation

The lab used a 32 MiB raw FAT16 volume image, created with mkfs.fat 4.2 and labeled CYBERLAB. It was mounted via a loop device during fixture preparation. The files were created in a known order with two-second pauses:

| File | Size | Purpose |
| --- | --- | --- |
| REPORT.TXT | 44 bytes | Fictional internal project report |
| ACCESS.LOG | 73 bytes | Synthetic timestamped transfer event |
| TRANSFER.TXT | 62 bytes | Fictional note to be deleted and recovered |

The transfer note was hashed before intentionally deleting it. The image was then unmounted, hashed, copied to working.img, and both files were made non-writable using chmod. This is a software-based simulated preservation workflow, not a hardware write-blocked acquisition or a formal legal chain of custody.

**Original SHA-256 image digest:**

```text
267640d6038bb21bb26b27b9c7cae8d431a97a5e2a58404d5ba8c0fbf3ab8efd
```

Evidence: [Image creation](01-image-creation.png), [mount verification](02-mount-verification.png), [fixture creation and original file hash](03-simulated-evidence.png), [deletion and preservation](04-evidence-preservation.png).

## 3. Deleted file discovery and recovery

The Sleuth Kit's fls output showed the allocated REPORT.TXT and ACCESS.LOG files at metadata addresses 4 and 5. The deleted note appeared at address 6 as `_RANSFER.TXT`. The missing first character is consistent with FAT deletion; its original filename is known from the controlled preparation stage.

```text
r/r 4:   REPORT.TXT
r/r 5:   ACCESS.LOG
r/r * 6: _RANSFER.TXT
```

The asterisk marks a deleted directory entry. The content was recovered using icat's deleted-file recovery option and written to a separate output file, not to the evidence image.

The recovered note displayed:

```text
SIMULATED TRANSFER NOTE: Report copied without authorization.
```

Both original and recovered note hashes were:

```text
3b93ae1e020b66cf5c05f1f01b5f7650324475aca3bf22c029e823f215b09b17
```

The automatic checksum comparison returned `recovered-transfer.txt: OK`. This confirms matching recovered content in this controlled test.

Evidence: [Deleted entry discovery](05-deleted-file-discovery.png), [Content recovery and verification](06-recovery-hash-verification.png).

## 4. Metadata and event correlation

The metadata examination with istat identified the following:

| Field | Finding |
| --- | --- |
| Metadata address | 6 |
| Allocation status | Not allocated |
| File attributes | File, Archive |
| Size | 62 bytes |
| First listed sector | 176 |
| Written time, UTC interpretation | 2026-12-23 10:21:20 |
| Created time, UTC interpretation | 2026-12-23 10:21:21 |
| Accessed field | 2026-12-23 (time displayed at midnight) |

The extracted activity log displayed:

```text
2026-12-23T05:21:19-05:00 SIMULATED EVENT: Internal report copied to USB
```

The offset-bearing log time corresponds to 10:21:19 UTC. The first istat output displayed the FAT timestamp as 10:21:21 EST, which was inconsistent with the known fixture-creation sequence. The examination was repeated with UTC interpretation; the note's creation timestamp was then displayed as 10:21:21 UTC, consistent with the simulated log and two-second creation pauses.

FAT timestamps lack an embedded timezone. Choosing UTC for these file entries was supported by the controlled preparation and the log's explicit offset; it should not be applied blindly to an unrelated FAT image. FAT written times have coarser resolution than creation timestamps, so the one-second differences between written and created fields are not interpreted as distinct, confirmed user actions. The access fields are date-only, and the change-time entries were unavailable in the generated timeline. No precise deletion timestamp was recovered from the FAT entry. The volume label creation time is also excluded from the event sequence because it was set by the image-creation tool and was inconsistent with the file timestamp convention.

### Relevant UTC timeline

| Date/time (UTC) | Source | Event or field |
| --- | --- | --- |
| 2026-12-23 10:21:16 | REPORT.TXT | Written |
| 2026-12-23 10:21:17 | REPORT.TXT | Created |
| 2026-12-23 10:21:18 | ACCESS.LOG | Written |
| 2026-12-23 10:21:19 | ACCESS.LOG | Created |
| 2026-12-23 10:21:19 | ACCESS.LOG content | Simulated transfer event |
| 2026-12-23 10:21:20 | _RANSFER.TXT | Written |
| 2026-12-23 10:21:21 | _RANSFER.TXT | Created |

The timeline supports the intended exercise sequence and the presence of a subsequently deleted note. It does not independently prove that a report was copied from a separate device or identify a real user responsible for a transfer. The log and note are synthetic statements intentionally written during preparation.

Evidence: [Metadata and simulated activity log](07-metadata-and-log.png), [UTC timeline](08-utc-timeline.png).

## 5. Autopsy examination

Autopsy Forensic Browser 2.24 was launched locally in Kali. A case named CyberLab_USB_001 and a host named CyberLab_USB were created. The host timezone was set to UTC and a verified copy of working.img was imported as a FAT16 volume with the logical mount label U:.

Autopsy calculated the following MD5 digest upon import:

```text
f529b245bb9a8b2253ed5e6cde2bdd1a
```

Import showed image ID img1 and volume ID vol1. File Analysis displayed the deleted 62-byte note and its metadata address in red, and the text was viewable in Deleted File Recovery Mode. Autopsy reported a parsing warning for the virtual $OrphanFiles entry; the relevant user-file entries remained visible and the deleted note content could be examined. The warning was observed but not diagnosed further.

Evidence: [Autopsy launch](09-autopsy-launch.png), [case creation](10-case-creation.png), [host creation](11-host-creation.png), [import settings](12-autopsy-import-settings.png), [import result and MD5](13-autopsy-image-import.png), [deleted file review](14-autopsy-deleted-file.png).

## 6. Final integrity verification

After the graphical investigation, the stored baseline checksum verified the original image, and fresh SHA-256 checks showed that the original image, working copy, and the Autopsy-imported copy all shared the exact original image digest above.

The matching checksums demonstrate that the image bytes remained unchanged throughout the observed investigation workflow. MD5 was only recorded as supplementary legacy tool output; SHA-256 was used as the primary integrity check.

Evidence: [Final integrity check](15-final-integrity-check.png).

## 7. Disposition and limitations

The controlled case successfully demonstrated preserved evidence, deleted-file recovery, integrity verification, metadata examination, UTC timeline reconstruction and graphical forensic review. A real investigation would additionally require authorized acquisition, formal evidence handling and chain-of-custody documentation, independent corroboration of allegations, and careful treatment of unavailable or ambiguous filesystem timestamps. The raw image and native case files were not exported for this repository. The screenshot-derived evidence inventory, hash values and timeline summary are transcriptions. The recovered text transcript was rebuilt with LF line endings and its 62-byte content was independently hash-checked against the displayed original digest.

## References

- [The Sleuth Kit: fls](https://www.sleuthkit.org/sleuthkit/man/fls.html)
- [The Sleuth Kit: istat](https://www.sleuthkit.org/sleuthkit/man/istat.html)
- [The Sleuth Kit: mactime](https://www.sleuthkit.org/sleuthkit/man/mactime.html)
- [Kali Linux: Autopsy](https://www.kali.org/tools/autopsy/)
- [dosfstools: mkfs.fat](https://manpages.debian.org/unstable/dosfstools/mkfs.fat.8.en.html)
