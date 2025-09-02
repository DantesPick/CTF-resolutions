Open ports: 80,139,445,10000,20000

![](images/Pasted%20image%2020241022220846.png)

* HTTP ports are 80,10000 and 20000
* SMB ports are 139 and 445
* Page at port 80 is the default apache2 site (nothing interesting)
* Page at 10000 redirects to **Webmin** login
![](images/Pasted%20image%2020241022221640.png)
* Page at 20000 redirects to **Usermin** login
![](images/Pasted%20image%2020241022221726.png)

![](images/Pasted%20image%2020241022222050.png)

* There are encoded credentials en the source code of the apache2 default page at http://192.168.145.134

![](images/Pasted%20image%2020241027132022.png)

It seems to be **brainfuck** encoding and after decoding it I got a password but no user...

`? : .2uqPEfj3D<P'a-3`

Since the SMB service is active I seemed logical to enumerate system users, I've already done this in windows systems using netexec but this is a linux machine and netexec doesn't work here. So I had to use a different tool named **enum4linux** and I could get some system users:

![](images/Pasted%20image%2020241027143030.png)

I tried to log in any of the web UI form before but none of the users listed worked with the password so I did a deeper enumeration using the same tool **enum4linux** with paremeter -a
("enum4linux -a <ip_address>") and I found 2 more users to add to my list:

![](images/Pasted%20image%2020241027144710.png)
Turns out that the user cyber was valid in the usermin app (port 20000):

`cyber : .2uqPEfj3D<P'a-3`

Once inside cyber's profile I started looking for any CVE that allowed me to gain a reverse shell and I found some, but soon I found a command shell available inside the dashboard so it could already execute commands in the target LOL.

![](images/Pasted%20image%2020241027145341.png)

Anyways I tried to send me a reverse shell to work more comfortably...

**==PRIVILEGE ESCALATION==**

Once inside I saw an executable "tar" very suspicious and, listing its capabilities and doing a little research about it I found that the capability allows to read files without having the permission to do so:

![](images/Pasted%20image%2020241027151959.png)
But there's no ssh key file, and "sudo" is not in the system...
So how would I escalate to root?

For this box I had to try another technique to escalate. There uses to be a shadow backup file named **.old_pass.bak**, owned by root in the directory **/var/backups** (I had to do some manual enumeration to find it). If I could use the tar tool with the vulnerable capability to read the password in this file, maybe I can escalate to user root...

![](images/Pasted%20image%2020241027152832.png)

And now lets do the magic...

![](images/Pasted%20image%2020241027153454.png)

It's done!

Now that I got a password I'm going to try if it works to escalate...

`root : Ts&4&YurgtRX(=~h`

And it worked!
Now I'm the machine's god!

![](images/Pasted%20image%2020241027153718.png)

<h1 style="background-color: green; text-align: center; color: white">TAGS</h1>

- Sistema: Linux
- Dificultad: Easy
- Webmin
- Usermin
- enum4linux
- getcap
- tar
