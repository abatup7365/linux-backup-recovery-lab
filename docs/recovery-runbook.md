# Setup and recovery walkthrough

## Understand the components

The workstation holds the working files. The external SSD holds completed, dated backup versions. The backup process copies selected data, while consistency handling produces usable SQLite copies. A restore copies a chosen version into a separate location, then checks its contents.

The operational helper and private service configuration are intentionally excluded. This repository documents the lab and a harmless file exercise; it does not install the user's full backup service.

## Planned fictional-file practice

These commands are provided for review and have not been run during the November 30 package preparation. They create a small temporary exercise on one computer. This is a copy-and-restore exercise, not an offsite or encrypted backup.

```bash
lab_dir=$(mktemp -d)
mkdir -p "$lab_dir/source" "$lab_dir/snapshot" "$lab_dir/restored"
printf 'fictional recovery exercise\n' > "$lab_dir/source/sample.txt"
cp -p "$lab_dir/source/sample.txt" "$lab_dir/snapshot/sample.txt"
cp -p "$lab_dir/snapshot/sample.txt" "$lab_dir/restored/sample.txt"
sha256sum "$lab_dir/source/sample.txt" "$lab_dir/restored/sample.txt"
cmp "$lab_dir/source/sample.txt" "$lab_dir/restored/sample.txt"
```

Pass when `cmp` exits 0 and both hash values match. Leave the temporary folder in place for review. No cleanup command is required.

## Real external-SSD restore

1. Privately confirm the expected drive identity and mounted filesystem before inspecting a backup. An empty mountpoint directory can exist while the SSD is disconnected.
2. Read the backup success record and last attempt result. Confirm a completed snapshot exists and contains the expected source coverage. A successful copy alone does not establish all intended files were included.
3. Select a harmless test file from a completed version. Record when that version was captured. Keep real filenames and locations out of public evidence.
4. Copy it into a fresh temporary recovery folder. Use a copy rather than editing the snapshot, especially when versions share hard-linked storage.
5. Compare against a known expected original with SHA-256 and a byte comparison. Inspect the recovered content.
6. Measure elapsed restore time and capture time separately. The recovery point measures how much recent work could be lost; recovery time measures how long restoration takes.
7. Record result, scope and date in sanitized evidence. A single file pass is a single file result.

## Failure handling and boundaries

If the target is absent, stop the backup attempt and investigate the mount identity rather than writing into an empty mountpoint directory. If capacity is low, report it and investigate recognized backups. Cleanup requires approval and can consider only recognized completed snapshots older than six calendar months while protecting Latest and the two newest. Live projects, incomplete copies and notebook pages remain protected.

The new monitoring project will observe these signals. It will not prune snapshots, change backup coverage or modify the live backup helper.
