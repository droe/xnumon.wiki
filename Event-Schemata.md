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

This event is produced whenever the agent status changes; currently
that's on start and stop.  Automatic configuration reloading is
implemented as full restart, producing a stop event with the old
config and a start event with the new config.
This event is meant for operational monitoring of agent status and
configuration across the fleet.
Except for crashed systems or crashed agents, you should see these
events always in start and stop pairs bracketing the other events
produced while the agent is running.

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

Logged in fixed intervals of `stats_interval` seconds and on agent
shutdown to capture the full run time of the agent.
The purpose of this event is to monitor various operational metrics
on agent health, audit(4) health, kext health, lost events, queue
and cache sizes, occurences and fatality of operating system bugs
in audit(4) and similar issues affecting the quality of the logs
produced.  Correct interpretation of these numbers requires a good
understanding of the relevant OS facility and agent source code.
The event can also serve as an agent heartbeat.

The more fatal of the events tracked by these metrics will also
produce debug output on stderr if the `debug` configuration
option is enabled.

```JavaScript
{
  "version":5,
  "time":"2018-07-24T11:09:49.858115000Z",
  "eventcode":1,
  // metrics related to the main event loop in evtloop.c
  "evtloop":{
    // Number of received audit events that had an unexpected
    // event type, namely that we did not ask the kernel for.
    "aueunknown":5,
    // Number of audit records that report a failed syscall
    // and were therefore ignored.
    "failedsyscall":1381,
    // Number of instances of specific audit(4) bugs already
    // reported to Apple, and how many of those were fatal,
    // i.e. could not be worked around.
    "radar38845422":240,
    "radar38845422_fatal":0,
    "radar38845784":0,
    "radar39267328":18217,
    "radar39267328_fatal":0,
    "radar39623812":3066,
    "radar39623812_fatal":0,
    // Number of audit events that were missing a required
    // token, not including those resulting from audit(4)
    // bugs already counted above.  These indicate unknown
    // audit(4) bugs, wrong assumptions of xnumon, or
    // non-backwards-compatible audit(4) changes (in order
    // or likelyhood).
    "missingtoken":0,
    "oom":0
  },
  // procmon.c
  // metrics related to the process monitoring core
  "procmon":{
    // Number of active processes currently active.
    "actprocs":266,
    // Number of executable images currently active.
    // Includes ancestors.
    "actexecimages":282,
    // Number of times procmon had to reconstruct a process
    // image by PID from the live system instead of using
    // audit(4) events.  This can happen immediately after
    // agent start or after a fork was missed for some other
    // reason.
    "liveacq":0,
    // Various different fatal event misses that could not
    // be worked around.  See procmon.c for details.
    "miss":{
      "bypid":0,
      "forksubj":0,
      "execsubj":0,
      "execinterp":0,
      "chdirsubj":0,
      "getcwd":0
    },
    "oom":0
  },
  // hackmon.c
  // metrics related to the interprocess hackery monitoring core
  "hackmon":{
    // Number of interprocess hackery events received by hackmon.
    "recvd":18408,
    // Number of interprocess hackery events actually processed
    // by hackmon because they were relevant.
    "procd":3471,
    "oom":0
  },
  // filemon.c
  // metrics related to the file monitoring core
  "filemon":{
    // Number of file events received by filemon.
    "recvd":504772,
    // Number of file events actually processed by filemon
    // because they were relevant.
    "procd":0,
    // Number of launchd plists that could not be read because
    // they already disappeared from disk again.
    "lpmiss":0,
    "oom":0
  },
  // kext/*.c
  // metrics related to the xnumon kernel extension
  "kext_cdevq":{
    // Number of notifications waiting to be read by xnumon.
    "buckets":0,
    // Number of processes currently executing or sleeping in the
    // kext's KAuth handler.
    "visitors":0,
    // Number of processes where xnumon failed to acknowledge the
    // notification within the time limit.  These processes get
    // released (deferred) although xnumon may not have acquired
    // all the information as configured in kextlevel.
    // The kext also reports this fact in the kernel message
    // buffer (dmesg).
    "timeout":0,
    // Number of processes which were released (deferred) after a
    // fatal error was encountered in the KAuth handler.
    "error":0,
    // Number of processes which were processed (deferred) by the
    // KAuth handler.
    "defer":1773,
    // Number of processes which were denied execve(2) by the
    // KAuth handler because their path would have exceeded the
    // maximum path length.
    "deny":0
  },
  // procmon.c
  // metrics related to the queue for kextlevel pre-acquired images
  "prep_queue":{
    // Pre-acquired images currently in the queue.
    "buckets":0,
    // Number of lookups into the queue by procmon code.
    "lookup":1751,
    // Number of lookups that failed to find the pre-acquired image.
    // A low number of misses is normal during agent start because
    // the kext and auditpipe are not in sync yet.
    "miss":2,
    // Number of queue items that were dropped after expiring.
    // A low number of drops is normal during agent start because
    // the kext and auditpipe are not in sync yet.
    "drop":10,
    // Number of queue items that were skipped during lookups.
    // Happens during misses and drops, and also when events are
    // received from the kext and the auditpipe in different order.
    "bktskip":164
  },
  // XNU bsd/security/audit/audit_pipe.c
  // metrics related to the auditpipe(4) kernel facility
  "aupi_cdevq":{
    // Queue buckets currently used.
    "buckets":0,
    // Maximum queue size.
    "bucketmax":1024,
    // Number of audit events inserted into auditpipe(2).
    "insert":594700,
    // Number of read(2) calls on the auditpipe(2) device.
    // Each read(2) call returns 1 or more events.
    "read":459185,
    // Number of audit events dropped in-kernel during insertion.
    // Sometimes, the kernel likes to drop audit events without
    // apparent reason despite the auditpipe(2) queue being empty;
    // seems to happen more frequently when file related audit
    // events are active.  Report to Apple if you see this happen.
    "drop":63
  },
  // work.c
  // metrics related to the work queue
  "work_queue":{
    // Number of log events waiting to be postprocessed
    "buckets":0
  },
  // log.c
  // metrics related to the log queue
  "log_queue":{
    // Number of log events waiting to be logged
    "buckets":0,
    // Logged event count by eventcode
    "events":[
      1,
      23,
      335,
      0,
      0
    ],
    "errors":0
  },
  // cachehash.c
  // metrics related to the cache mapping file stat to hashes
  "hash_cache":{
    "buckets":308,
    "bucketmax":12288,
    "put":308,
    "get":2037,
    "hit":1729,
    "miss":308,
    "inv":0
  },
  // cachecsig.c
  // metrics related to the cache mapping hashes to code signatures
  "csig_cache":{
    "buckets":296,
    "bucketmax":12288,
    "put":296,
    "get":2015,
    "hit":1719,
    "miss":296,
    "inv":0
  },
  // cacheldpl.c
  // metrics related to the cache tracking known launchd plists
  "ldpl_cache":{
    "buckets":565,
    "bucketmax":1536,
    "put":565,
    "get":0,
    "hit":0,
    "miss":0,
    "inv":0
  }
}
```

### Eventcode 2: image-exec

Logged when a process successfully replaces its executable image by
calling one of the `execve(2)` family or `posix_spawn(2)` syscalls.

tbd

### Eventcode 3: process-access

Logged when a process successfully accesses another process by
using the `task_for_pid` Mach API or the `ptrace(2)` syscall,
regardless of whether the access results in code injection or
other manipulation of the executable state, or not.

tbd

### Eventcode 4: launchd-add

Logged when a process adds or modifies a Launch Agent or
Launch Daemon plist file in the global or per-user launchd
configuration directories.

tbd