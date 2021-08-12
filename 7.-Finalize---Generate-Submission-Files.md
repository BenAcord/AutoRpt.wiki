### Finalize - Generate Submission Files
Once all the report markdown files are content complete it is time to finalize them into a PDF file and 7z archive.  The `finalize` option does this automatically and updates boilerplate values from the template to reflect your input.

This example will compile a report for the OSCP.
```
$ autorpt.py finalize

 ▄▄▄· ▄• ▄▌▄▄▄▄▄      ▄▄▄   ▄▄▄·▄▄▄▄▄
▐█ ▀█ █▪██▌•██  ▪     ▀▄ █·▐█ ▄█•██  
▄█▀▀█ █▌▐█▌ ▐█.▪ ▄█▀▄ ▐▀▀▄  ██▀· ▐█.▪
▐█ ▪▐▌▐█▄█▌ ▐█▌·▐█▌.▐▌▐█•█▌▐█▪·• ▐█▌·
 ▀  ▀  ▀▀▀  ▀▀▀  ▀█▄▀▪.▀  ▀.▀    ▀▀▀ 
              Tag your work



[+] What is your student ID, if required (eg. OS-12345, N/A)? OS-12345
[+] What is your full email address? first.last@mysite.com

[i] From the following list, what syntax highlight style should be used for code in the report?
   Recommendation: lighter styles are easier to read.  Dark styles include: espresso, zenburn, and breezedark.
        0. pygments
        1. tango
        2. espresso
        3. zenburn
        4. kate
        5. monochrome
        6. breezedark
        7. haddock
[+] Pick a number for the style: 0
[i] Style set to pygments
[i] Generating PDF report ./report/OSCP_OS-12345_exam_report.pdf
[i] Generating 7z archive ./report/OSCP_OS-12345_exam_report.7z
```