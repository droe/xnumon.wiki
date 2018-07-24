The following are all the log events currently produced by xnumon with
all possible fields set.  For practical reasons, they are annotated using
comments in JavaScript syntax.

### Structure common to all eventcodes

```JavaScript
{
  // Version of the event schema, equivalent to LOGEVT_VERSION in logevt.h.
  // Incremented with every release that modifies the schema in any way.
  "version":5,
  // Timestamp of the event (not the logging) in ISO 8601 with subseconds.
  // Depending on agent workload, logging of the event may be delayed.
  "time":"2018-07-23T22:11:32.132021000Z",
  // One of the eventcodes below.
  "eventcode":0,
  // ... fields specific to the eventcode ...
}
```

### Eventcode 0: xnumon-ops

```JavaScript
{
  "version":5,
  "time":"2018-07-23T22:11:32.132021000Z",
  "eventcode":0,
  // "start": Agent started.
  // "stop":  Agent stopped.
  "op":"start",
  "build":{
    // Version of xnumon, composed of last release version, number of
    // commits since last release, and commit ID.
    "version":"0.1.5-3-g71dfc7a",
    // Build date.
    "date":"2018-07-24",
    // Build information for developers.
    "info":"V:GIT"
  },
  "config":{
    // Path the config file was loaded from.
    "path":"/Library/Application Support/ch.roe.xnumon/configuration.plist",
    // Effective configuration after loading the config file, applying
    // command line overrides and possibly downgrading settings due to
    // runtime failures.  See default configuration file for details.
    "id":"example-0.1.5",
    "launchd_mode":true,  // -d command line argument
    "debug":false,
    "events":"0,1,2,3,4",
    "stats_interval":3600,
    "kextlevel":"hash",   // kextlevel will be "none" if kext failed to load
    "hashes":"sha256",
    "codesign":true,
    "resolve_users_groups":true,
    "omit_mode":false,
    "omit_size":false,
    "omit_mtime":false,
    "omit_ctime":false,
    "omit_btime":false,
    "omit_groups":false,
    "omit_apple_hashes":true,
    "ancestors":"unlimited",
    "logdst":"file",
    "logfmt":"json",
    "logoneline":true,
    "logfile":"/var/log/xnumon.log",
    "limit_nofile":8192,
    "suppress_image_exec_at_start":true,
    "suppress_image_exec_by_ident":3,
    "suppress_image_exec_by_path":1,
    "suppress_image_exec_by_ancestor_ident":0,
    "suppress_image_exec_by_ancestor_path":1,
    "suppress_process_access_by_subject_ident":4,
    "suppress_process_access_by_subject_path":0
  },
  // Operating system version information, equivalent to sw_vers(1).
  "system":{
    "name":"Mac OS X",
    "version":"10.11.6",
    "build":"15G22010"
  }
}
```

### Eventcode 1: xnumon-stats

tbd

### Eventcode 2: image-exec

tbd

### Eventcode 3: process-access

tbd

### Eventcode 4: launchd-add

tbd