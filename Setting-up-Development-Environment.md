Welcome to the WALA-CodeNetRCOS wiki!

To run WALA-CodeNet on a Windows environment, I downloaded Docker and updated my WSL2 to run commands on Windows PowerShell. 

Ex of command ran on PowerShell:
 docker run -ti julianwindows/wala:walacodenet /bin/bash

Running this command allowed for the image to be processed and I can also now access it on the Docker application. 

If ran correctly, the output should look similar to this:

(base) dolby@Julians-MBP AnalysisGraphGenerator % docker run -ti julianwindows/wala:walacodenet /bin/bash
To run a command as administrator (user "root"), use "sudo <command>".
See "man sudo_root" for details.

wala@13a3a701cab3:~$ ls
AnalysisCodeGenerator  IDE  ML  WALA  jython  jython3
wala@13a3a701cab3:~$