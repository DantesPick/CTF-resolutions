![](images/Pasted%20image%2020250119161642.png)
Open ports: 135,139,445,49152,49153,49154,49155,49156,49157

![](images/Pasted%20image%2020250119161905.png)

* After the initial 2 scans the first thing I noticed was that the OS was a Windows 7...
* I already know that old Windows versions are vulnerable to eternalblue so I ran a scan using the "vuln" script just in order to confirm it was vulnerable
* As seen below I could confirm that this machine was vulnerable to **ms17-010** aka **Eternalblue**

![](images/Pasted%20image%2020250119162301.png)

And then I decided to use the module available in metasploit to exploit it with the following configurations:

![](images/Pasted%20image%2020250119162544.png)

After exploiting the vulnerability I gained a meterpreter session as **NT-AUTHORITY/SYSTEM** so I was already able to read both the user and root flag lol.

The easiest machine ever.

<h1 style="background-color: green; text-align: center; color: white">TAGS</h1>

* Sistema: Windows
* Dificultad: Easy
* Metasploit
* Eternalblue (ms17-010)
