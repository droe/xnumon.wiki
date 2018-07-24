Due to the lack of a kext signing certificate (see [issue #6](https://github.com/droe/xnumon/issues/6)), testing the kext in a larger variety of real-world setups has not been a priority yet.  This page is an attempt to collect information on what compatibility testing has already been done.  In particular, testing xnumon with kernel extension alongside with other security solutions, especially those involving kernel extensions.  Please share your test results by opening a [new issue](https://github.com/droe/xnumon/issues/new) or dropping me an [e-mail](mailto:daniel@roe.ch)!

### xnumon 0.1.5 with kext

* Objective Development [Little Snitch](https://www.obdev.at/LittleSnitch) 4.1.2 (5175), on 10.11 El Capitan  
  🍏 no known issues
* Facebook [osquery](https://osquery.io/) 3.2.6 (without process auditing, without osquery kext), on 10.11 El Capitan  
  🍏 no known issues
* [Splunk Enterprise](https://splunk.com/) 7.1.0, 7.1.2, on 10.11 El Capitan  
  🍏 no known issues
* Objective-See [BlockBlock](https://objective-see.com/products/blockblock.html) 0.9.9.1, 0.9.9.3, on 10.11 El Capitan  
  🍎 higher audit event drop rate when using file monitoring, possibly related to the current xnumon event loop design (see [issue #33](https://github.com/droe/xnumon/issues/33))  
  🍎 fsevents warnings that BlockBlock is not keeping up with filesystem events, suspecting issues in the way BlockBlock accesses `/dev/fsevents` directly

In addition, the kext has been successfully tested with many regular (i.e. no kernel code) browsers, office applications, photo/audio/video editing, cloud sync, gaming etc. without any issues.