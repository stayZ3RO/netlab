# Before publishing

- Use RFC 5737 documentation addresses in examples. Keep each gateway and host in its documented subnet.
- Use role names for machines. Check filenames and link targets as well as visible text.
- Stage new files, then run `bash scripts/check.sh` from the repository root. The public safety scan reads tracked files.
- Open every new or changed screenshot at full resolution. Check for addresses, MACs, hostnames, SSIDs, account names, device serials and credentials. Crop sensitive details or cover them with solid opaque boxes, then inspect the exported image.
