![](images/Pasted%20image%2020250418113554.png)

Open ports: 21,22,139,445,3632

![](images/Pasted%20image%2020250418114306.png)

- The ftp port is open and it allows anonymous authentication  
- The ssh port is open and the openssh version is quite old (There should be active CVE's)  
- The smb ports are open (139 and 445)  

First I tried to look for shared files via ftp but despite I could log in, I didn't find anything useful...

![](images/Pasted%20image%2020250418125022.png)

There were no files at all...  
Also I found this version of **vsftpd** to be vulnerable due to the possible creation of a backdoor by injecting a ":)" face in the login process. But this didn't work either despite I tried many exploits and I even tried to exploit it manually. The backdoor port doesn't seem to open (6200).

I paused the trials with **CVE-2011-2523** (the vsftpd one) and decided to go and look for shared files via SMB.

Surprisingly it was possible for me to log in anonymously via SMB and I had access to the /tmp folder:

![](images/Pasted%20image%2020250418125457.png)

So I accessed this folder via "smbclient" and found the following files and folders:

![](images/Pasted%20image%2020250418125604.png)

As seen above, most of them doesn't even have data so I didn't even try to download them.

I tried to download the ".X0-lock" file but it had no information of interest...

Then I downloaded the "vgauthsvclog.txt.0" file and there it had information about logs but nothing I could use by the moment...

![](images/Pasted%20image%2020250418130029.png)

Then I realized this machine had lots of old, and possible vulnerable versions of its services, like I just saw for ssh, ftp but I haven't look for a vulnerability at SMB. So I look for the SMB service and version and I found out that it's **samba 3.0.20**, which has a vulnerability even available in metasploit:

![](images/Pasted%20image%2020250418134123.png)

I'm gonna do a little more of research before go an exploit this and I discovered this it's **CVE-2007-2447**

==The MS-RPC functionality in smbd in Samba 3.0.0 through 3.0.25rc3 allows remote attackers to execute arbitrary commands via shell metacharacters involving the (1) SamrChangePassword function, when the "username map script" smb.conf option is enabled, and allows remote authenticated users to execute commands via shell metacharacters involving other MS-RPC functions in the (2) remote printer and (3) file share management.==

First I'll try to exploit it the automated way... Metasploit, and second I'll try to look for a PoC on the internet.

The metasploit module worked at the first try and not only that... I'M ROOT!

![](images/Pasted%20image%2020250418134629.png)

I now can get the user and root flags but I'll try to exploit this with another script and then manually...

The PoC I used from github worked as well...

![](images/Pasted%20image%2020250418142229.png)

But now I want to exploit it manually, so first I logged in via SMB with **smbclient** using a null session as before...

![](images/Pasted%20image%2020250418143528.png)

When I list the possible commands with "help" I can see all the smb command I can execute and I'm particularly interested in the **logon** option:

![](images/Pasted%20image%2020250418143732.png)

For the nature of the vulnerability, If I want to exploit it manually, I'm supposed to inject a command via the username the following way:

![](images/Pasted%20image%2020250418144411.png)

It worked!, now that I have RCE it's time to execute a reverse shell manually...

![](images/Pasted%20image%2020250418145243.png)  
![](images/Pasted%20image%2020250418145310.png)

And that's how I pwned Lame gg.

<h1 style="background-color: green; text-align: center; color: white">TAGS</h1>

- Sistema: Linux
- Dificultad: Easy
- ftp
- vsftpd
- CVE-2011-2523
- smb
- smbmap
- smbclient
- samba
- metasploit
- CVE-2007-2447
