With the release of 0.1.7 containing a signed kext, testing the kext in a larger variety of real-world setups has become a priority.  In particular, testing xnumon with kernel extension alongside with other enterprise security solutions, especially those involving kernel extensions.  Please share your test results by opening a [new issue](https://github.com/droe/xnumon/issues/new) or dropping me an [e-mail](mailto:daniel@roe.ch) if you are worried about privacy.

### xnumon 0.1.7 with kext version 0.1.7 (signed, otherwise identical to 0.1.0)
* [McAfee Endpoint Security for Mac](https://www.mcafee.com/enterprise/en-in/products/endpoint-security-for-mac.html) 10.2.3, on 10.12 Sierra  
  🍏 no known issues
* [Google GRR Rapid Response](https://github.com/google/grr) 3.2.1.1, on 10.12 Sierra  
  🍏 no known issues
* [Objective Development Little Snitch](https://www.obdev.at/LittleSnitch) 4.2.x, 4.1.x, on 10.12 Sierra  
  🍏 no known issues
* [Facebook osquery](https://osquery.io/) 3.2.6 (w/o osquery kext), on 10.12 Sierra  
  🍏 no known issues
* [Splunk Enterprise](https://splunk.com/) 7.1.x, on 10.12 Sierra  
  🍏 no known issues
* Microsoft Company Portal 1.11, on 10.12 Sierra  
  🍏 no known issues

### xnumon 0.1.6 with kext version 0.1.0 (unsigned)

* [McAfee Endpoint Security for Mac](https://www.mcafee.com/enterprise/en-in/products/endpoint-security-for-mac.html) 10.2.3, on 10.12 Sierra  
  🍏 no known issues
* [Objective Development Little Snitch](https://www.obdev.at/LittleSnitch) 4.1.2, 4.1.3, on 10.11 El Capitan, 10.12 Sierra  
  🍏 no known issues
* [Google GRR Rapid Response](https://github.com/google/grr) 3.1.0.2, 3.2.1.1, on 10.11 El Capitan, 10.12 Sierra  
  🍏 no known issues
* [Facebook osquery](https://osquery.io/) 3.2.6 (w/o osquery kext), on 10.11 El Capitan, 10.12 Sierra  
  🍏 no known issues
* [Splunk Enterprise](https://splunk.com/) 7.1.0, 7.1.2, on 10.11 El Capitan, 10.12 Sierra  
  🍏 no known issues
* [Objective-See BlockBlock](https://objective-see.com/products/blockblock.html) 0.9.9.1, 0.9.9.3, on 10.11 El Capitan, 10.12 Sierra  
  🍏 no known issues

In addition, the kext has been successfully tested with many regular (i.e. no kernel code) browsers, office applications, photo/audio/video editing, cloud sync, gaming etc. on 10.11, 10.12, 10.13 and 10.14 without any issues.