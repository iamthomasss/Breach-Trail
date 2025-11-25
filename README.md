# Breach-Trail


## Objective

The objective of this project is to develop a fully automated memory-dump analysis and disk/memory carving on a compromised windows system, document and package the output into a single ZIP file. 
<br />

## Overview

This project involves a two part solution that will extract process lists, network connections, hashes, registry hives and produce a report. 

### Features of the Project:
1. Automate memory analysis: <br />
   . Check dump validity <br />
   . Choose between Volatility 2 or 3 <br />
   . Extract processes, network, DLLs, commands, hashes registry and SIDs <br />
   
2. Automate HDD & memory file carving: <br />
   . Check root <br />
   . Install tools <br />
   . Carve automatically with multiple tools <br />
   . Saving outputs in directories <br />
   . Detect network files <br />
   . Harvest human-readable files
4. Reporting: Indicate timestamps, count and list of all files, generating a text report, ZIP outputs into one file.
<br />
<br />


## Skills Learned

1. <b>Functions</b>: Using modular programming by breaking tasks into functions.
   <br />
   <br />
2. <b>Conditionals</b>: Used to validate if the file is a valid memory dump by checking output strings.
   <br />
   <br />
3. <b>Case Statements</b>: Used to create a user menu for selecting the Volatility version.
   <br />
   <br />
4. <b>User Input</b>: Interacting with the user to get filenames and choices.
   <br />
   <br />
5. <b>Redirection</b>: Saving command outputs to text files and appending logs to a report.
   <br />
   <br />
6. <b>Error Handling</b>: Redirecting standard error (2>/dev/null) to keep the terminal clean.
   <br />
   <br />
7. <b>Versioning</b>: Understanding the syntax difference between Volatility 2 (Python 2 based, uses profiles) and Volatility 3 (Python 3 based, no profiles).
    <br />
    <br />
8. <b>Triage Process</b>: The 'imageinfo' (Vol2) and 'windows.info' (Vol3) commands show you know the first step is identifying the operating system and architecture.
    <br />
    <br />
9. <b>Key Artifact Analysis</b>: The script targets the "Big 5" of memory forensics: <br />
   . Processes (pslist): To find hidden or malicious processes. <br />
   . Network (netscan): To find active C2 (Command & Control) connections. <br />
   . Command Line (cmdline): To see what commands the attacker typed. <br />
   . Libraries (dlllist): To detect DLL injection attacks. <br />
   . Registry & Users (hivelist, getsids): To identify user accounts and registry paths. <br />
    <br />
    <br />
10. <b>Text Manipulation</b>: Extracting the correct "Profile" string from an output, to store in a variable and reused immediately. 
    <br />
    <br />
11. <b>Hash Dumping</b>: The script attempts to dump password hashes.
    <br />
    <br />
12. <b>Impacket Usage</b>: How to use the <b>SAM, SYSTEM, and SECURITY</b> hives to extract NTLM hashes offline.
    <br />
    <br />
13. <b>Chain of Custody/Logging</b>: Adhering to best practices by recording the start and end time. 
    <br />
    <br />
14. <b>Reporting</b>: Generate report function creates a summary, as providing documentation is also an important step in forensics. 
    <br />
    <br />
15. <b>Evidence Packaging</b>: Using the zip files function to ensure all evidence are archived together, preserving the state of the analysis. 
    <br />
    <br />
17. <b>foremost</b>: Understand how to recover files based on headers and footers (Magic Bytes).  
    <br />
    <br />
18. <b>binwalk</b>: Looks for embedded file signatures.
    <br />
    <br />
19. <b>bulk_extractor</b>: Scans the raw disk stream for patterns (e.g. emails, network files).
    <br />
    <br />
20. <b>Automating Tool Provision</b>: Using commands (if dkpg -l | grep -q | "$tool") to check the current state of the system and whether a tool exists before trying to install it. 
    <br />
    <br />
21. <b>Config-Driven Logic</b>: By making my script modular (instead of hardcoding keywords, I'm using external file), I can change the target keywords without editing the script code.
    <br />
    <br />
22. <b>Data Sanitization</b>: Using 'grep' to filter the output of strings into manageable text files.
    <br />
    <br />
23. <b>Root Check</b>: Ensures the script has the necessary raw read permissions for disk images or system directories.
    <br />
    <br />
23. <b>File Validation</b>: Prevents the script from crashing later by verifying the output immediately.
    <br />
    <br />
24. <b>Looping through directories</b>: Instead of listing files manually, I implment lopping through an array of directories.
    <br />
    <br />



## Tools Used

1. Volatility 2.5
2. Volatility 3
3. Bulk_Extractor
4. Foremost
5. Binwalk
6. Impacket-secretsdump
<br />
<br />

## Results 

### Memory Analysis Output
1. Total run time: 35 seconds
2. Files Extracted: <br />
   . vol2_commands.txt <br />
   . vol2_dll_list.txt <br />
   . vol2_hashes.txt <br />
   . vol2_network_connections.txt <br />
   . vol2_pslist.txt <br />
   . vol2_registry_info.txt <br />
   . vol2_sids.txt <br />
   . vol3_commands.txt <br />
   . vol3_dll_list.txt <br />
   . vol3_hashes.txt <br />
   . vol3_network_connections.txt <br />
   . vol3_processes.txt <br />
   . vol3_registry_info.txt <br />
   . vol3_sids.txt <br />
   

### File Carving Outputs
1.Total Carve Time: 1 Minute 47 Seconds
2. Files Extracted: <br />
    . Bulk_Extractor: 2749 files <br />
    . Foremost: 414 files <br />
    . Binwalk: 4065 signature hits <br />
<br />
<br />
   
   

## Screenshots of project

### Memory Analysis with Bash Script

### Input the filename for analysis. Concurrently, vol2 and vol3 will verifiy if it's a valid memory dump. 
<img src="https://i.imgur.com/8ugkGRX.png" height="80%" width="80%" />
<br />
<br />

### Selection of Volatility Version (Vol 2)
<img src="https://i.imgur.com/n6LucP5.png" height="80%" width="80%" />
<br />
<br />

### pslist running
<img src="https://i.imgur.com/QV8Zm9H.png" height="80%" width="80%" />
<br />
<br />

### cmdline running 
<img src="https://i.imgur.com/aZMVJys.png" height="80%" width="80%" />
<br />
<br />

### netscan running
<img src="https://i.imgur.com/H1EiOFs.png" height="80%" width="80%" />
<br />
<br />

### Archive all outputs into a zip file
<img src="https://i.imgur.com/oTnpQaR.png" height="80%" width="80%" />
<br />
<br />

### windows.pslist running (Vol 3)
<img src="https://i.imgur.com/hZZKjCq.png" height="80%" width="80%" />
<br />
<br />

### windows.netscan running (Vol 3)
<img src="https://i.imgur.com/Hk11Fit.png" height="80%" width="80%" />
<br />
<br />

### windows.cmdline running (Vol 3)
<img src="https://i.imgur.com/K66T2YY.png" height="80%" width="80%" />
<br />
<br />

### impacket-secretsdump running (Vol 3)
<img src="https://i.imgur.com/GnK30TD.png" height="80%" width="80%" />
<br />
<br />

### Archive all outputs into a zip file (Vol 3)
<img src="https://i.imgur.com/IzMwAEm.png" height="80%" width="80%" />
<br />
<br />

### Example of report detailing (Vol 3)
<img src="https://i.imgur.com/GvpnPyJ.png" height="80%" width="80%" />
<br />
<br />

### Example of zip file contents (Vol 3)
<img src="https://i.imgur.com/hKz0YLJ.png" height="80%" width="80%" />
<br />
<br />


### HDD & Memory File Carving with Bash Script

### Check if the script is run as root and input the target file once verified
<img src="https://i.imgur.com/ZTiCSSy.png" height="80%" width="80%" />
<br />
<br />

### Check if software are updated and if there's any missing tools 
<img src="https://i.imgur.com/w9ZMYH3.png" height="80%" width="80%" />
<br />
<br />

### Running of the tools (binwalk, bulk_extractor and foremost)
<img src="https://i.imgur.com/tm2pZIR.png" height="80%" width="80%" />
<br />
<br />

### Arching all outputs and compress into a zip file
<img src="https://i.imgur.com/kIlrYUt.png" height="80%" width="80%" />
<br />
<br /> 

### Example fo Report detailing the time, list and number of files carved using dedicated tools
<img src="https://i.imgur.com/zTt95YU.png" height="80%" width="80%" />
<br />
<br />

### Example of zip file
<img src="https://i.imgur.com/DIozFBL.png" height="80%" width="80%" />
<br />
<br />
