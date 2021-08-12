### Situation Report
The sitrep parameter is an on-the-fly status logger of what you are thinking at that moment.  It's a means of keeping track of interesting findings, recognition of a rabbit trail, a quick note about taking a break, or anything else important to you at the time.

This type of stream of conscious logging is helpful for lessons learned after the event ends.

A sitrep can be logged from any location at any time.  There's no need to keep the file open as AutoRpt will log with the active engagement.  AutoRpt also writes to this log for its own functionality so a coherent timeline of its activity and your own is kept.  For example, if a new sitrep is logged now it will appear after the sitrep created by AutoRpt's startup above.
`$ autorpt sitrep Kicking off AutoRecon scans`

Contents of the log are available for review through three means: 
- `autorpt sitrep list` - displays the log and exits AutoRpt
- the sitrep menu
- or opening the plaintext file in report/sitrep.log.

```Bash
$ autorpt sitrep

  ▄▄▄· ▄• ▄▌▄▄▄▄▄      ▄▄▄   ▄▄▄·▄▄▄▄▄ 
 ▐█ ▀█ █▪██▌•██  ▪     ▀▄ █·▐█ ▄█•██   
 ▄█▀▀█ █▌▐█▌ ▐█.▪ ▄█▀▄ ▐▀▀▄  ██▀· ▐█.▪ 
 ▐█ ▪▐▌▐█▄█▌ ▐█▌·▐█▌.▐▌▐█•█▌▐█▪·• ▐█▌· 
  ▀  ▀  ▀▀▀  ▀▀▀  ▀█▄▀▪.▀  ▀.▀    ▀▀▀  
             Tag your work


[    SITREP  (Situation Report)    ]

  1. List all sitrep entries
  2. Add new sitrep log entry

  3. Main Menu
  4. Quit
>  1

    SITREP Log Entries    

 2021-08-11 18:54   Startup initiated new working directory for granny: /home/kali/Documents/AutoRpt/training/hackthebox/granny-20210811
 2021-08-11 18:56   Kicking off AutoRecon scans
```

Manually looking at the sitrep.log from the terminal.
```Bash
(kali㉿kali)-[~/…/training/hackthebox/granny-20210811/report]
└─$ cat sitrep.log 
2021-08-11 18:54 - Startup initiated new working directory for granny: /home/kali/Documents/AutoRpt/training/hackthebox/granny-20210811
2021-08-11 18:56 - Kicking off AutoRecon scans
```