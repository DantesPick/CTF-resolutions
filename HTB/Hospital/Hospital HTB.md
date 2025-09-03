![](images/Pasted%20image%2020250427192052.png)

Open ports: 22,53,88,135,139,389,443,445,464,593,636,1801,2103,2105,2107,2179,3268,3269,3389,5985,6404,6406,6407,6409,6613,6631,8080,9389,23785

![](images/Pasted%20image%2020250427201712.png)
![](images/Pasted%20image%2020250427201742.png)

- This machine looks to be an Active Directory DC  
- There are 2 http services at 443 and 8080  
- This looks like an AC environment  
- SMB signing with NULL session is disabled (I need credentials)  

There's a login and register functionality in the http service on port 8080. There's another **Webmail** login at port 443, but I'm only allowed to create an user on the service at 8080.  

I created an account and logged in. It seems like I'm able to upload image and pdf files as a medical record:

![](images/Pasted%20image%2020250428125114.png)

Php files are not allowed to submit, but I'll try to fuzz for web extensions so I can find any useful extension that is not banned...  

I found the extension ".phar" is possible to upload and I made a test with a file using the "phpinfo()" function as follows:  

![](images/Pasted%20image%2020250428125502.png)

Now it's uploaded and I can see my uploaded resources in the /uploads directory (which I previously found using **dirsearch**):  

![](images/Pasted%20image%2020250428125626.png)

I looked into this php info file for the disabled functions in order to know if I was able to use any command execution function and I found out that most of them are already disabled (system, exec, shell_exec, passthru, etc...).  

![](images/Pasted%20image%2020250428130022.png)

But I looked for more command executions functions in order to see if there was any non banned one, and I discovered that I might use "popen", however I've never used this php function so I'm gonna study it and see if I can trigger an RCE to get a Reverse Shell.  

I created a php payload myself using popen and it worked, I bypasse the filters and also used a function that is not blacklisted to execute comands!!!  

![](images/Pasted%20image%2020250428131559.png)

![](images/Pasted%20image%2020250428131635.png)

I got a reverse shell as user **www-data** but I found out that this is not the ip address of the machine, what makes me think this is a subsystem and not the target machine. I found a "config.php" file inside the root directory of de web page and it contains credentials for a connection to the database.  

`root : my$qls3rv1c3!`

I found an **admin** and a **patient** password hash, I'll try to crack them using either john or hashcat:  

`admin : $2y$10$caGIEbf9DBF7ddlByqCkrexkt0cPseJJ5FiVO1cnhG.3NLrxcjMh2`  
`patient : $2y$10$a.lNstD7JdiNYxEepKf1/OZ5EM5wngYrf.m5RxXCgSud7MVU6/tgO`

I cracked the admin's hash really quickly:  

![](images/Pasted%20image%2020250428135719.png)

`admin : 123456`  
`patient : patient`  

I don't know what are these credentials used for but I'm gonna try to log in at the web pages first...  

Going deeper and after a while I discovered this kernel version is quite old so this could be vulnerable to something, the kernel is from 2023:  

![](images/Pasted%20image%2020250429001825.png)

I looked for a way to exploit this and after a research I found this is vulnerable to ==CVE-2023-2640 CVE-2023-3262: GameOver(lay) Ubuntu Privilege Escalation==  

And the repository that I found containing this information has the perfect exploit to try https://github.com/g1vi/CVE-2023-2640-CVE-2023-32629.git  

I tried it and I got root at first try lol. But do not forget I'm inside a subsystem, not inside the actual machine.  

![](images/Pasted%20image%2020250429004801.png)

I looked for a lot of stuff in the system as root but I didn't find anything useful. After a while I realized I could read the "/etc/shadow" file containing the password hash of user **drwilliams**.  

I'll copy the password hash and try to break it once again with john  

![](images/Pasted%20image%2020250429162540.png)

`drwilliams : qwe123!@#`

The first thing I tried after I got these credentials is logging in the Machine's webmail portal and it worked!  

![](images/Pasted%20image%2020250429165021.png)

I also tried to check if this user existed in the system via smb with netexec and it seems like this is a system user as well...  

![](images/Pasted%20image%2020250429165143.png)

I found a quite interesting mail inside, Idk at all what this means but I think this is gonna be useful nearly in the future...  

![](images/Pasted%20image%2020250429165402.png)

Doing a little of research about what GhosScript was, I found the following info:  

==Ghostscript is a suite of software based on an interpreter for Adobe Systems' PostScript and Portable Document Format page description languages. Its main purposes are the rasterization or rendering of such page description language files, for the display or printing of document pages, and the conversion between PostScript and PDF files.==  

I also found this software to have a vulnerability that allows RCE:  

*A remote code execution vulnerability in the Ghostscript document conversion toolkit, widely used on Linux systems, is currently being exploited in attacks.*  

*Ghostscript comes pre-installed on many Linux distributions and is used by various document conversion software, including ImageMagick, LibreOffice, GIMP, Inkscape, Scribus, and the CUPS printing system.*  

*Tracked as [CVE-2024-29510](https://nvd.nist.gov/vuln/detail/CVE-2024-29510), this format string vulnerability impacts all Ghostscript 10.03.0 and earlier installations. It enables attackers to escape the -dSAFER sandbox (enabled by default) because unpatched Ghostscript versions fail to prevent changes to uniprint device argument strings after the sandbox is activated.*  

=======  

After this I tried different exploits and PoC's to exploit this vulnerability but non of them worked... maybe there's another vulnerability. Reading the same article I found this info at the end...  

*"The best mitigation against this vulnerability is to update your installation of Ghostscript to v10.03.1. If your distribution does not provide the latest Ghostscript version, it might still have released a patch version containing a fix for this vulnerability ," Codean Labs added.*  

*One year ago, the Ghostscript developers patched another critical RCE flaw (==CVE-2023-36664==) also triggered by opening maliciously crafted files on unpatched systems.*  

So now I'm gonna try this CVE...  

The last CVE worked indeed! and now I got a reverse shell into the Windows machine as user **drbrown.hospital**:  

![](images/Pasted%20image%2020250430112147.png)

<h1 style="background-color: red; text-align: center; color: white">PRIVILEGE ESCALATION</h1>

Since this is an Active Directory environment the first thing I think of is uploading sharphound.exe to this machine to collect data and then analyze it with Bloodhound. When I got the results in a zip file I shared them via SMB like this...  

First I started a SMB server in my kali linux machine:  

![](images/Pasted%20image%2020250430112834.png)

Then I copied the zip file from the comprimised Windows machine to my SMB server (linux machine), inside the shared resource named "kaliShare":  

![](images/Pasted%20image%2020250430112941.png)

Now I can start analyzing with Bloodhound....  

After a while looking for possible escalation vector in Bloodhound I didn't find anything useful. So I tried a different approach, once I was inside the machine I enumerated processes using the command "ps" and something got my attention:  

![](images/Pasted%20image%2020250430130332.png)

This is the process of "Internet Explorer", it's weird to have it open in a CTF so I guess there's a user browsing through internet with Internet Explorer. So I decided to generate a meterpreter shell to start a keylogger and see if I could get something interesting...  

Since I guess someone is browsing I decided to turn on a Keylogger from metasploit to see if I was able to caught anything useful but I didn't get anything  

Another thing I hadn't realized is that in the directory "C:\Users\drbrown.HOSPITAL\Documents" I could find a **ghostscript.bat** file, I didn't read it at the beginning but now I read it and it contains a hard coded password in it.... I'm so idiot!  

`? : chr!$br0wn`

Going to the root directory of the machine I found an unusual directory named "xampp". I already know what xampp is but I'm interested on whats inside the directory...  

![](images/Pasted%20image%2020250501005017.png)

it seems like this directory contains the whole "Roundcube" project served on port 443. To be more specific the directory containing the Roundcube project is this one:  

![](images/Pasted%20image%202025050105353.png)

I checked for the privileges that I have in this directory and I see that indeed I can **read** and **write** inside the htdocs directory... maybe I can upload a web shell and if this whole service i being run by an administrative user I can escalate my privileges!  

![](images/Pasted%20image%202025050105949.png)

So I create the web shell in the directory and then access it to see which user runs this... and I got it !!!  

![](images/Pasted%20image%202025050111253.png)

![](images/Pasted%20image%202025050111338.png)

And now I just executed the payload in the url and now I'm **nt authority/system**  

![](images/Pasted%20image%202025050113427.png)

Y así es como pwnee Hospital GG

<h1 style="background-color: green; text-align: center; color: white">TAGS</h1>

- Sistema: Windows
- Dificultad: Medium
- File Upload
- php
- phpinfo
- .phar
- disable_functions
- popen
- john
- kernel vulnerability
- CVE-2023-2640
- CVE-2023-3262
- GameOverLay
- /etc/shadow
- webmail
- roundcube
- netexec
- GhostScript
- .eps
- CVE-2023-36664
- impacket-smbserver
- xampp
- icacls
