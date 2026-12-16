# TrueNAS Storage and Verified File Recovery on Proxmox

![Local · Windows SMB client → ZFS dataset; Local · snapshot → recover one file; Offsite · configuration export → B2; Offsite · retrieve archive → verify integrity](overview.svg)

[Editable diagram](overview.drawio)

## Business problem

A storage operator needs to answer two different recovery questions: can a user get back an overwritten file, and can an administrator retrieve the appliance configuration if the host is lost? Each needs its own evidence and covers a different failure.

## Tools used and what they do

| Tool | Purpose |
| --- | --- |
| Proxmox and PCI passthrough | Give the TrueNAS guest ownership of a physical disk controller. |
| TrueNAS and ZFS | Manage a four-drive RAIDZ2 pool, the test dataset and its local snapshots. |
| SMB and a Windows client | Write and read the test file through the same interface a user sees. |
| Backrest, Restic and Backblaze B2 | Back up the protected configuration export and retrieve a copy from offsite storage. |

## Before you start

Use an existing disposable dataset, a Windows account permitted to modify its test share, and administrator access for the snapshot and configuration operations. The recorded test dataset was unencrypted at rest. Choose encryption and access settings appropriate for your data before placing real files there.

## Build your own

1. **Trace the storage path.** Confirm which guest owns the controller, which disks back the pool and which dataset is mounted at the SMB share path. For an existing pool, inspect the layout without reinitializing the disks.
2. **Establish a known file.** From a Windows client, write a uniquely named test file and save its SHA-256 digest. Snapshot the test dataset, then replace the file contents through SMB. Record the second digest as a check that the overwrite produced different bytes.
3. **Recover only that file.** Copy the original version from the snapshot, verify it under a temporary name and restore it to the intended path. Read it again from Windows and compare its SHA-256 with the original. For example, use `Get-FileHash -Algorithm SHA256 -LiteralPath $testFile` with `$testFile` set to the SMB path.
4. **Test configuration recovery separately.** Export the appliance configuration, protect the export and its secret seed, and back it up to a restricted offsite repository. Retrieve a fresh copy, compare the archive hash with the original and verify database integrity in an isolated workspace.

## Proof it worked

| Recovery question | Observed result |
| --- | --- |
| Did the share enforce access restrictions? | The authorized Windows account created, read and deleted a sample. A separate account authenticated to the server and received access denied when opening the test share. |
| Was the earlier file restored and readable over SMB? | Windows read back the restored file through SMB and its SHA-256 matched the original. Other dataset contents were left in place. |
| Could the periodic task create a snapshot? | The task was configured for 02:15 America/Chicago with seven-day retention, skipping unchanged data. Running it produced a recovery point before the one-off drill snapshot was removed. That run alone does not establish a history of unattended daily snapshots. |
| Can the configuration archive be retrieved offsite? | The archive retrieved from B2 matched the original SHA-256 and passed SQLite integrity checking. An appliance configuration import was outside the drill. |
| Can the share survive total pool loss? | The test dataset had local snapshots only. Losing the entire pool would also lose those snapshots. The B2 archive held appliance configuration; it contained no backup of the shared files. |

## Troubleshooting, scaling and production use

If a user can authenticate but cannot open the share, inspect the SMB share permissions and dataset filesystem ACL separately. If the file is absent from a snapshot, check the dataset, snapshot time and SMB mapping before restoring anything. RAIDZ2 and snapshots share the same physical pool. For production data, size snapshot retention against the rate of change, select an independent destination for file backups and rehearse recovery from that destination. Track configuration recovery separately from shared-file recovery.

## Closeout

Retain scheduled recovery points according to policy. Keep configuration exports and seeds in restricted storage; the public walkthrough needs only the recovery outcome.
