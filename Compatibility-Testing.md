Some initial notes on compatibility testing of xnumon with kernel extension with other security solutions, especially those involving kernel extensions.  Please share your test results by opening a [new issue](https://github.com/droe/xnumon/issues/new) or dropping me an [e-mail](mailto:daniel@roe.ch)!

### Tests with xnumon 0.1.5

* Objective Development [Little Snitch](https://www.obdev.at/LittleSnitch) 4.1.2 (5175), on 10.11 El Capitan  
  🍏 no known issues.
* Objective-See [BlockBlock](https://objective-see.com/products/blockblock.html) 0.9.9.1, 0.9.9.3, on 10.11 El Capitan  
  🍋 significantly higher audit event drop rate when using file monitoring  
  🍎 fsevents warnings that BlockBlock is not keeping up with filesystem events, suspecting issues in the way BlockBlock accesses `/dev/fsevents` directly
* Facebook [osquery](https://osquery.io/) 3.2.6 (without process auditing, without osquery kext), on 10.11 El Capitan  
  🍏 no known issues
* [Splunk Enterprise](https://splunk.com/) 7.1.0, 7.1.2, on 10.11 El Capitan  
  🍏 no known issues