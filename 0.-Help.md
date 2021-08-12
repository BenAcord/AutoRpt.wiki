### Displaying help
Sometimes it is good to read a man page or a bit of documentation.  autorpt will display help if any of the following options are submitted: `-h`, `help`, `--help`.

```
$ autorpt.py help

 ▄▄▄· ▄• ▄▌▄▄▄▄▄      ▄▄▄   ▄▄▄·▄▄▄▄▄
▐█ ▀█ █▪██▌•██  ▪     ▀▄ █·▐█ ▄█•██  
▄█▀▀█ █▌▐█▌ ▐█.▪ ▄█▀▄ ▐▀▀▄  ██▀· ▐█.▪
▐█ ▪▐▌▐█▄█▌ ▐█▌·▐█▌.▐▌▐█•█▌▐█▪·• ▐█▌·
 ▀  ▀  ▀▀▀  ▀▀▀  ▀█▄▀▪.▀  ▀.▀    ▀▀▀ 
              Tag your work


USAGE:
autorpt.py [ help | startup | vuln | ports | sitrep \{message\}| finalize | settings ]
                                                                                                                          
WHERE:
  help:      Display this listing of usage and examples.
  startup:   Create a clean working directory for a new engagement.
  vuln:      Record a confirmed vulnerability with CVSS scoring and MITRE ATT&CK attributes.
  ports:     (AutoRecon specific) Quick display of all open ports per target.
  sitrep:    Record a status update of your current progress or display the menu.
  finalize:  Compile markdown files into a desired output file format.
  settings:  Configuration settings.

EXAMPLES:                                                                                                                 
When you are ready to start an exam or training:
    autorpt.py startup
Log a verified vulnerability:
    autorpt.py vuln
Display vulnerability list:
    autorpt.py vuln list
Log your current status:
    autorpt.py sitrep pwned buffer overflow
...Or
    autorpt.py sitrep Stuck trying to exploit system X:8001/login.php via SQLi.  May be a rabbit trail.
...Or use the menu system:
    autorpt.py sitrep
Display the sitrep log:
    autorpt.py sitrep list
After AutoRecon completes, display the ports:
    autorpt.py ports
Compile the markdown into a polished report document
    autorpt.py finalize
```