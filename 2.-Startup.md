### Startup - Scafold Working Directory Structure
Similar to how tools like autorecon and nmapAutomator create subdirectories for organizing enumeration output files during the pentest, autorpt does something similar for reporting.  The startup option creates a working directory for the selected training or exam along with a report subdirectory.  

By default this working subdirectory is created in /home/kali/Documents/AutoRpt but can be changed in the the settings menu or directly in the /home/kali/.config/AutoRpt/config.yml.  

Startup then populates a barebones targets.txt file for recon scripts and copies a markdown template file for each major section of the final report.  These files are numbered similar to chapters and named with the respective system point value.  A tree structure is displayed showing the new exam home.

After running `autorpt startup` change to the newly created exam directory (eg. `cd oscp`) before running any scan tools.  This will keep all recon output subdirectories in the exam directory.

```
$ autorpt.py startup

 ▄▄▄· ▄• ▄▌▄▄▄▄▄      ▄▄▄   ▄▄▄·▄▄▄▄▄
▐█ ▀█ █▪██▌•██  ▪     ▀▄ █·▐█ ▄█•██  
▄█▀▀█ █▌▐█▌ ▐█.▪ ▄█▀▄ ▐▀▀▄  ██▀· ▐█.▪
▐█ ▪▐▌▐█▄█▌ ▐█▌·▐█▌.▐▌▐█•█▌▐█▪·• ▐█▌·
 ▀  ▀  ▀▀▀  ▀▀▀  ▀█▄▀▪.▀  ▀.▀    ▀▀▀ 
              Tag your work


[    Startup    ]

Startup will first create a directory structure for the engagement.
(eg. training/hackthebox/waldo)

Select the type of engagement:
  0.  training
  1.  ctf
  2.  exam
  3.  bugbounty
  4.  pentest
  99 for main menu
>  0
Enter the platform or company name:
  0.  hackthebox
  1.  tryhackme
  2.  vulnhub
  3.  provinggrounds
  4.  virtualhackinglabs
  5.  sansnetwars
  6.  websecurityacademy
  99 for main menu
>  0
What is the box name?
(eg. waldo, kenobi, etc.
>  granny
sitrep logged
Templates successfully copied to report directory.  Here's the new structure:
                                                                                                                          
granny-20210811/
├── config.yml
├── README
├── report/
│   ├── 0-execsummary.md
│   ├── 1-granny.md
│   ├── 6-closing.md
│   └── sitrep.log
└── targets.txt
```