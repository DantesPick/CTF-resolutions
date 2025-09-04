![](images/Pasted%20image%2020250421105151.png)

Open ports: 53,88,135,139,389,445,464,593,636,3268,3269,5985,9389,49664,49674,49686,49691,49710

![](images/Pasted%20image%2020250421113406.png)

![](images/Pasted%20image%2020250421113419.png)

- SMB is active
- Is an AC environment
- Kerberos is active
- LDAP is active
- WINrm is active

I enumerated shared resources via SMB and I found some interesting files...

![](images/Pasted%20image%2020250421114334.png)

I downloaded the "UserInfo.exe.zip" file and unzipped it on my machine, it contains the following .dll, .exe, and .config files:

![](images/Pasted%20image%2020250421121452.png)

Checking the file type of UserInfo.exe shows that it is a .Net executable. As we are using a Linux system we have two ways to proceed. Decompiling the executable to see what it does or using Wine to attempt to run it.

I checked everything I could but I didn't find anything (not even in the config file), so next thing I'll try is to decompile the .Net executable

<h1 style="background-color: orange; text-align: center; color: white">ILSpy</h1>

In order to decompile the .Net executable we can use Avalonia ILspy, which is a cross-platform version of ILSpy that works on Linux. First let's download it from the releases page.

`wget https://github.com/icsharpcode/AvaloniaILSpy/releases/download/v7.2-`
`rc/Linux.x64.Release.zip`

Now I just decompress it and run the ILSpy executable:

![](images/Pasted%20image%2020250421124322.png)

![](images/Pasted%20image%2020250421130009.png)

Now I'm just gonna upload the executable file to see what I got here...

I notice the function getUset, findUser, LdapQuery and Protected. There's a password inside the Protected function that is encoded and it uses the key "armando" to decode it...

? : 0Nv32PTwgYjzg9/8j5TbmvPd3e7WhtWWyuPsyO76/Y+U193E

Idk what type of encoding this is but I'm going to find out...

![](images/Pasted%20image%2020250421140530.png)

`ldap : nvEfEK16^1aM4$e7AclUf8x$tRWxPWO1%lmz`

Now I'm gonna try to connect to the LDAP server with the credentials I already own using **ldapsearch** as follows:

![](images/Pasted%20image%2020250421145405.png)

And it connects but it shows a lot of info, so I'm gonna use **Apache Directory Studio** to connect and search for something useful

![](images/Pasted%20image%2020250422233415.png)

Now I have a much clearer way to see all the data inside the LDAP server...

After looking in for a while I discovered a user object in the server which has a non default variable "info" that looks pretty like a password...

![](images/Pasted%20image%2020250422234223.png)

`support : Ironside47pleasure40Watchful`

Further down we can also see that this user is a member of the Remote Management Users
group, which allows them to connect over WinRM

![](images/Pasted%20image%2020250422234549.png)

Now I'm trying these credentials first with netexec and see If I'm available to connect via WINrm...

And It's possible!

![](images/Pasted%20image%2020250422234700.png)

Now I got the user flag and I'm gonna pave my way to Administrator...

<h1 style="background-color: red; text-align: center; color: white">PRIVILEGE ESCALATION</h1>

Now That I got the user flag, I'm gonna try to analyze possible ways of escalating with **bloodhound**.

![](images/Pasted%20image%2020250423213530.png)

I think I have discovered a way to escalate to Administrator:

![](images/Pasted%20image%2020250423213505.png)

I tried secretsdump to get the administrator hash since I saw the DCsync attribute available but it didn't work at all

![](images/Paste%20image%2020250423222423.png)

Soon I noticed in bloodhound that I was member of three groups: Remote management, domain users & shared support accounts... the third one took my attention.

When I made it to the "OUTBOUND OBJECT CONTROL" section, I saw that I had **1 Group Delegated Object Control**:

![](images/Pasted%20image%2020250423222920.png)

And now I see that members of the "SHARED SUPPORT ACCOUNDS" have the **GenericAll** privilege over the domain controller (the target machine in this case), if I right clic the privilege I can see more details about how to exploit it:

There are 2 ways to exploit this said by bloodhound (windows or linux method), but I'll try to do it the way of tito s4vi jsjsjs

I downloaded **Powermad** to my linux machine and then uploaded it to the target machine as user "support":

![](images/Pasted%20image%2020250424021100.png)

![](images/Pasted%20image%2020250424021249.png)

![](images/Pasted%20image%2020250424024401.png)
![](images/Pasted%20image%2020250424024339.png)
![](images/Pasted%20image%2020250424024458.png)

![](images/Pasted%20image%2020250424024728.png)

<h1 style="background-color: blue; text-align:center; color:white">AUTOMATED ESCALATION WITH Impacket tools</h1>

![](images/Pasted%20image%2020250427185059.png)

![](images/Pasted%20image%2020250427185230.png)
![](images/Pasted%20image%2020250427185510.png)

<h1 style="background-color: green; text-align: center; color:white">TAGS</h1>

- Sistema: Windows
- Dificultad: Easy
- SMB
- smbclient
- .NET executable
- Avalonia ILSpy
- Active Directory
- LDAP
- ldapsearch
- Apache Directory Studio
- WINrm
- eivl-winrm
- Bloodhound
- secretsdump
- Shared Support Accounts
- OUTBOUND OBJECT CONTROL
- Group Delegated Object Control
- GenericAll
- Resource-Based Constrained Delegation
- Powermad
- Impacket
- addcomputer
- rbcd
- getST
- psexec
