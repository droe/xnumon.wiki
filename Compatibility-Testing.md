Some initial notes on compatibility testing of xnumon including kernel extension with other security solutions involving KAuth or other kernel extension code.

If you have tested the xnumon kext along with any other security tooling, please let us know the results!

### Tests with xnumon 0.1.5

* Objective Development [Little Snitch](https://www.obdev.at/LittleSnitch) 4.1.2 (5175), 10.11 El Capitan, no known issues.
* Objective-See [BlockBlock](https://objective-see.com/products/blockblock.html) 0.9.9.3, significantly higher audit event drop rate when using file monitoring, plus fsevents warnings that BlockBlock is not keeping up with filesystem events, suspecting issues in the way BlockBlock accesses `/dev/fsevents` directly.
* Facebook [osquery](https://osquery.io/) 3.2.6 (without process auditing, without osquery kext), no known issues.
