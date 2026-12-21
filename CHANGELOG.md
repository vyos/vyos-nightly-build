## vyos-1x
- op-mode: T9831: show signing certificate and issuer chain in secure-boot detail
   - PR: vyos/vyos-1x#5744
- interfaces: T9630: rename an ethernet interface with a single command
   - PR: vyos/vyos-1x#5729
- vpp: T9776: Apply only CGNAT interface changes on commit
   - PR: vyos/vyos-1x#5709


## vyos-build
- Revert "wpa: T9761: use wpa 2.11-8 from upstream Debian sources"
   - PR: vyos/vyos-build#1401
- smoketest: T9630: cover renaming ethernet interfaces
   - PR: vyos/vyos-build#1396
- Kernel: T9309: ipt-netflow: update to 3cc6a62 to fix IN_PKTS always exported as zero
   - PR: vyos/vyos-build#1394
- smoketest: T9831: match the signer and issuer chain in "show secure-boot detail"
   - PR: vyos/vyos-build#1405


