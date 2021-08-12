### Vulnerabilty Log
The vuln parameter is used to log validated vulnerabilities to a CSV file in the report directory.  This menu driven process prompts for key attributes.  A few key things to note.  

If the CVSS 3 score is known it can be entered as shown in the example below.  If the score is not known it will prompt for every calculating field and use the CVSS module to calculate the score for you.

The final piece of the vulnerability is to associate it with the MITRE ATT&CK Framework tactic and technique.  The first prompt will select the correct ATT&CK framework from: mobile, pre, ics, and enterprise.  The second associates the tactic and the final displays the techniques associated with the selected tactic.

The values entered are shown for verification and, if approved, are written to the report/vulns.csv file.

Example of logging a _dummy_ vulnerability.
```Bash
$ autorpt vuln                                                                                                      1 ⨯

  ▄▄▄· ▄• ▄▌▄▄▄▄▄      ▄▄▄   ▄▄▄·▄▄▄▄▄ 
 ▐█ ▀█ █▪██▌•██  ▪     ▀▄ █·▐█ ▄█•██   
 ▄█▀▀█ █▌▐█▌ ▐█.▪ ▄█▀▄ ▐▀▀▄  ██▀· ▐█.▪ 
 ▐█ ▪▐▌▐█▄█▌ ▐█▌·▐█▌.▐▌▐█•█▌▐█▪·• ▐█▌· 
  ▀  ▀  ▀▀▀  ▀▀▀  ▀█▄▀▪.▀  ▀.▀    ▀▀▀  
             Tag your work


[    Vulnerabilities    ]

  1. Add a new vulnerability
  2. List all vulnerabilities
  3. Modify an existing vulnerability
  4. Remove a vulnerability
                                                                                                                          
  5. Main Menu
  6. quit
> 1

    Add Vulnerability    

For which target?
Or '99' to go back to the menu.                                                                                           
0.  192.168.x.x
>  0
What is the port number [0-65535]?
>  443
What is the name for this vulnerability?
(eg. Remote code injection in Vendor_Product_Component)                                                                   
>  RCE in search form train/search.php 
Describe the business impact: 
>  Initial compromise
Do you have a comment for where you left off? 
>  Exploring the limits of what will execute and checking web directories 
sitrep logged

    CVSS 3 Scoring    

Do you know the Overall CVSS v3 Score? [Y|N]
>  y
What is the score?
>  5.6
If known, paste the CVSS Vector string here or hit Enter to skip (eg. AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N 
>  

    MITRE ATT&CK    

Which MITRE ATT&CK Framework applies?
Press 99 for main menu.                                                                                                   
  0. mobile
  1. pre
  2. ics
  3. enterprise
>  3
What is the Tactic?
Or 99 to return to the ATT&CK menu.                                                                                       
  0. collection
  1. command-and-control
  2. credential-access
  3. defense-evasion
  4. discovery
  5. execution
  6. exfiltration
  7. impact
  8. initial-access
  9. lateral-movement
  10. persistence
  11. privilege-escalation
  12. reconnaissance
  13. resource-development
>  8
Pick a Technique?
Or 99 to return to the tactic menu.                                                                                       
  0. Drive-by Compromise
  1. Exploit Public-Facing Application
  2. External Remote Services
  3. Hardware Additions
  4. Phishing
  5. Replication Through Removable Media
  6. Supply Chain Compromise
  7. Trusted Relationship
  8. Valid Accounts
>  1

-----------------------------                                                                                             
  Verify the data entered.                                                                                                
-----------------------------                                                                                             
 [Target]                   192.168.x.x
 [Port]                     443
 [Name]                     RCE in search form train/search.php
 [CVSS Overall Score]       5.6
 [CVSS Severity]            Medium
 [Business Impact]          Initial compromise
 [Comment]                  Exploring the limits of what will execute and checking web directories
 [MITRE ATT&CK Tactic]      initial-access
 [MITRE ATT&CK Technique]   Exploit Public-Facing Application

Are these values correct? [Y|N]  > y
sitrep logged
```