# Linux Backup and Recovery Lab

A $0, AI-assisted home-lab project covering versioned Linux file backups, external-SSD storage management, and verified file recovery.

[Read the Medium article](https://medium.com/@marcelbatupe/building-a-linux-backup-lab-and-learning-to-test-recovery-102e82915f2b)

## Goals and skills

Preserve earlier file versions, verify recovery with checksums, understand backup failure modes, and manage finite SSD capacity. Skills include Linux administration, rsync, user-level scheduling, SQLite consistency checks, SHA-256 validation, storage investigation, and clear operational documentation.

## Architecture

```mermaid
flowchart LR
    W[Linux workstation] --> P[Versioned file backup process]
    P --> S[External Samsung SSD]
    S --> R[Restore to separate temporary folder]
    R --> V[SHA-256 verification]
    W -. planned .-> F[Future second desktop or practice VM]
```

The second desktop is unconfirmed. A same-host VM is practice infrastructure and shares the original computer's failure domain. A real offsite tier remains planned.

## Recorded results

These are dated observations, not current capacity or recovery guarantees.

| Evidence | Recorded result |
| --- | --- |
| November 28, 2026 at 20:12:13 UTC | Successful backup, rsync exit 0 |
| Filesystem capacity at that observation | df reported about 458G total, 400G used, 59G available, 88% usage |
| Generated SQLite storage consolidation | 374 byte-identical copies consolidated, 74,077,315,072 bytes reclaimed (about 69 GiB) |
| Completed snapshots during consolidation | Preserved |
| Earlier post-optimization real backup | Successful, with seven database integrity checks and one selected-file restore hash match |
| Synthetic recovery exercise | Six checks passed using fictional data |
| Optimization fixtures | Five focused checks passed |

`df -h` uses binary-size units displayed with G on this system. Do not confuse the reported filesystem capacity with the SSD's nominal marketing capacity. Different observations were taken at different times.

See [validation](docs/validation.md) for provenance and test scope. The project verifies selected files and database copies. Full-machine bare-metal recovery, a real VM backup destination and cloud backup remain unimplemented.

## Evidence images

![External Samsung SSD beside the Dell workstation, identifying label removed](assets/ssd-workstation-redacted.png)

Physical lab equipment. The workstation service-tag area is redacted.

![Sanitized backup-status summary dated November 28](assets/backup-status-terminal.png)

Presentation of the supplied backup status and capacity figures. The image uses terminal styling and an illustrative command. It is evidence of recorded results, not a reproducible command transcript or proof of a live service today. See the validation notes.

## Walkthrough

Start with the [setup and recovery runbook](docs/recovery-runbook.md). It includes a small fictional-file exercise and a separate checklist for your real backup. Restore into a new folder and compare hashes before relying on recovery.

## Recovery objectives

The working preference is about 15 minutes of potential data loss, with four hours only a possible fallback and a day unacceptable. Confirm whether that tolerance refers to lost work, restoration time, or both. A 15-minute schedule alone cannot guarantee a 15-minute recovery point when the SSD is absent or a backup fails. Recovery duration has not been benchmarked against a target in this package.

## Planned next steps

1. Time a fresh, controlled fictional-file restore and record its recovery point and recovery duration separately.
2. Add local monitoring of backup freshness, failure state and SSD capacity.
3. Practice an isolated network backup target when suitable hardware or a VM is available.
4. Evaluate physical/offsite separation later within the $0 budget.

## Safety and licensing

[Security and privacy](SECURITY.md) describes publication boundaries and safe restore practice. Public files exclude actual private paths, identifiers and raw backup logs. The MIT license covers original documentation, examples and supplied project assets under the user's authority; third-party tools retain their own licenses. Photo rights should be confirmed by the author during publication review.
