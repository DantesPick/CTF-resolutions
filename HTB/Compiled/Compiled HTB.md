10.10.11.26 
Open ports: 3000,5000,5985
(winrm port open)

![](images/Pasted%20image%2020240913231633.png)

![](images/Pasted%20image%2020240913232228.png)

* There are 2 websites running in port 3000 and 5000. They're a gitea repo and an online C++, C# and .net compiler (name of the machine.)

* The website app running in port 5000 is using python in the back (possible SSTI ?)
* The python app uses Flask
* The git version that is running in the Windows victim is 2.45.0 according to the "Calculator" repo found in port 3000
* This git version is vulnerable to CVE-2024-32002 (RCE)

==***EXPLOTATION***==

I found a PoC for this CVE at https://github.com/amalmurali47/git_rce.git but I had to modify it and the final version is in the /exploits directory of the machine.

After that, I had to create an account into the Gitea web UI running in port 3000 under the name of "canario" and created two empty repositories named "hook" and "captain".

After doing the last, now it's time to run the modified PoC and then it clones the necessary contents into the empty repos I just created in the machine.

When the repos are cloned, I finally set the URL to the "captain" repo in the Compiler web page running in port 5000. It may take a few attempts but at the end I received a rev shell on port 4444 with my listener. 

I am user Richard but there's no flag in anywhere...

==***PIVOTING TO EMILY***==

There was another user named "emily" and since there's no flag I guess that's the one I have to pivot. There's a database file in the path: 'C:\\Program Files\\gitea\\data\\gitea.db'.

***At this point I discovered a security issue with the box (an unintended one), and it's the fact that the credentials (the real ones), of people who explodes the initial git vulnerability through the previous PoC are kept in this file in plain text. I got scared when I saw my credentials...

Anyways I found a hash for the password of user 'emily' and I broke it with a crafted python cracker that can be found in the /exploits directory. (I don't honestly know how it works since I was more worried about hurrying so nobody notices my real credentials are in there in plain text), and right after cracking the emily's password I restarted the machine so my credentials get erased from it.

emily:12345678

I could log in using "evil-winrm" and I found the user flag

==***PRIVILEGE ESCALATION***==

Inside the machine I found out that there was an old version of Visual Studio running (2019), and yes, there was a priv-esc CVE for it (CVE-2024-20656). But exploiting it wasn't too easy...

https://github.com/Wh04m1001/CVE-2024-20656

I found a C exploit on github for it, but it had to be run on Visual Studio to compile, and since it was mandatory to compile it (I needed the resulting .exe file), I saw myself obligated to install Visual Studio on my Desktop PC.

I didn't know how to use Visual Studio, so compiling the PoC was a challenge and I made a lot of mistakes:

* First, I had to modify the exploit a little bit 

![](images/Pasted%20image%2020240917033009.png)  

*Modifying the "Program Files" path and changing the VS version to 2019 in the cmd variable*

![](images/Pasted%20image%2020240917033239.png)  

Setting the path to the shell to copy (reverse_shell.exe), the shell.exe file can be built with msfvenom and the shell must be set into a directory in which the user "emily" has privileges (wrx).

* Second, I had to configure the PoC as a project of VS rather than a Folder or a set of files... And this is because if it isn't a project it'd be impossible for me to switch between "debug" and "release" mode for compiling, which leads me to step three...

* The project has to be obligatorily compiled in "release" mode, if it's compiled in "debug" mode the exploit just WONT work. So once the file "main.cpp" is set as a project, the next step is switch the compiling mode to "release"

* And right after that I configured an specific directory inside the project to save the resulting exploit.exe, named "Release". I don't know if it was completely necessary but I did so to avoid issues.

And now it's time to test the exploit....

I needed 3 files in total:  
++ pwned.exe <--- the msfvenom payload  
++ Expl.exe <--- the Visual Studio compiled exploit  
++ RunasCs.exe <--- necessary to execute the "Expl.exe" without limitations of the shell  

![](images/Pasted%20image%2020240917034827.png)  

*pwned.exe creation using msfvenom*

Once I had the three of them I saved them into the next path of the target machine:  
C:\\users\\emily\\Documents\\

And I used RunasCs to trigger the exploit (of course I prepared a nc listener in port 4444 before that)

![](images/Pasted%20image%2020240917035217.png)  

*Explotation process*

And I got the admin shell on my listener:

![](images/Pasted%20image%2020240917035419.png)

![](images/Pasted%20image%2020240917035541.png)

***==Conclusion:==***  
I won't ever play this fucking machine again in my whole damned life

<h1 style="background-color: green; text-align: center; color: white;">TAGS</h1>

- Sistema: Windows
- Dificultad: Medium
- Winrm
- Gitea
- Git
- CVE-2024-32002
- CVE-2024-20656
- msfvenom
- RunasCS
- Visual Studio
