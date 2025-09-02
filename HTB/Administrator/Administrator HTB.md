![](images/Pasted%20image%2020241205175422.png)

Initial credentials: 

`Olivia: ichliebedich`

Open ports: 21,53,88,135,139,389,445,464,593,636,3268,3269,5985,9389,47001,49664,49665,49666,49667,49670,55637,55642,55645,55665,55697,64433

![](images/Pasted%20image%2020241205180407.png)
User enum in the system is posible thanks to SMB and the initial credentials:

![](images/Pasted%20image%2020241205180643.png)

![](images/Pasted%20image%2020241205180657.png)

* The given credentials are valid for SMB connections
* The given credentials are NOT valid for FTP connections
* The given credentials are valid for winrm connections

It's possible to connect via **evil-winrm**:

![](images/Pasted%20image%2020241205183018.png)

But there's no flag anywhere so I guess I have to pivot to another user.

I tried to read shares but there weren't any useful shares:

![](images/Pasted%20image%2020241216151852.png)

<h1 style="background-color: blue; text-align: center; color: white">USING BLOODHOUND</h1>

Since there're a lot more of users and this is an Active Directory environment It's necessary to use Bloodhound to trace potential Attacking vectors. It's the first time I use Bloodhound so I'm going there little by little...

First I used Bloodhound to extract information from the domain in which I can use bloodhound to view:

![](images/Pasted%20image%2020241216152817.png)

Then I moved the results in the .zip file to the /content directory of Administrator. From there I just uploaded those results to Bloodhound and started analyzing the node that I have already pwned and I see Olivia has a "First Degree Object Control" (FDOC) to user Michael.

![](images/Pasted%20image%2020241216162515.png)

![](images/Pasted%20image%2020241216161945.png)

![](images/Pasted%20image%2020241216162004.png)

GenericAll simply gives full access over a target user account. Easiest way is using net user to change the account password.

![](images/Pasted%20image%2020241216162713.png)

Once that I have owned Michael, I'm gonna try to analyze the michael's node in Bloodhound. Michael also has a FDOC riight over Benjamin, which is **ForceChangePassword**

![](images/Pasted%20image%2020241216163255.png)

Simplest way to abuse ForceChangePassword if you don’t have a shell is use rpcclient with setuserinfo2.

![](images/Pasted%20image%2020241216164428.png)
Checking Bloodhound for benjamin doesn’t have any rights but he is a member of Share Moderators group. Let’s try the creds on ftp.

There is a backup file which is password safe 3. Downloading the file to my machine.

![](images/Pasted%20image%2020241216165627.png)

I can use pwsafe to open the file but it asks me for a password that I don have.

After a research over hashcat I discovered that hashcat had a psafe3 option. Using the mode 5200 to crack, gives the password.

![](images/Pasted%20image%2020241216170036.png)

Eurekaa ! I got the password

`Backup.psafe3 : tekieromucho`

![](images/Pasted%20image%2020241216170356.png)

Enumerating the 3 users on Bloodhound, only emily is useful. Emily has a FDOC which allows GenericWrite on ethan user.

`emily : UXLCI5iETUsIBoFVTj8yQFKoHjXmb`

I found the user flag in emily's Desktop !

![](images/Pasted%20image%2020241216173054.png)

<h1 style="background-color: blue; text-align: center; color: white;">PRIVILEGE ESCALATION</h1>

If you don’t know what kerberosting is, simply if a Domain Account has SPN registered, an attacker can request Service Ticket using Kerberos, extract the ticket (for example with PowerView or GetUserSPNs.py) and try to crack it offline. But in our case ethan user doesn’t have a SPN registered. So what we can do is, using our GenericWrite we can create a SPN for ethan user then request a ticket and try to crack it with the help of targetedKerberoast.py.

![](images/Pasted%20image%2020241216171452.png)

![](images/Pasted%20image%2020241216184540.png)

Command:
`python3 targetedKerberoast.py -d administrator.htb -u emily -p UXLCI5iETUsIBoFVTj8yQFKoHjXmb -v` 

Making this work was a challenge, I had to add the domain tho the /etc/hosts file (vhost) and I had to made some changes on my system date because an error of the script. References of the solution here: https://medium.com/@danieldantebarnes/fixing-the-kerberos-sessionerror-krb-ap-err-skew-clock-skew-too-great-issue-while-kerberoasting-b60b0fe20069

Kerberos ticket for ethan
`$krb5tgs$23$*ethan$ADMINISTRATOR.HTB$administrator.htb/ethan*$e4944584f6978f06a6d4ac7a8d934d37$d8eb9928255f0a5bdb1620953f9ccaf0660a83d183faf7fb82fb1336a20326d1e4875da9e71904dfee32d9fd96b74619a39429c985da1634f80e1019c0d4a25b4311cf33e3e9d23536f7ddb4a08558026ec1ad8ea30d1c16a9ab2f6477886c2abbd708479ee124758ce954f0cdf4ac85dc23c90c2b5413c503ed569104ec8d30fe663e28e7d6bbd7af34b26d78efea01e27254634a24539d2a79cdb5c4c161a0527862d072cd283f06ad2f27a665dccb9f64e46bb6d47ee709841617cb7bf79901ad3adfd057f8e4a3015c12ac9be66942a2c977f2abd14db589dd11e29d56b1a2c6e513b22002473e3fd122a0d7a3bd821095488341b6f9303a3e1ac83cb714290cd823fe881928dedaba305edeb641a2d545e04b30cfbac52fe9b3495d73e252c855b9dad7c2c7b0dde5f1fc0f036cba7d0f7cde627fbffbc3b218c9603a352a684c4a0930bec487562ae974fe3d233dfa7e9f33c53c645ca159f10ea55ea1e037c6ca573ba6dee02e4d72f076f836783302935d7fcf7336d7a26abdcb671f015121126217bfa0e4c7f279b061077424a37d299157693c8de122fbe52a179988ef9a4a45cccb79051d29ad2c12a5fad2575f196377c6ccf4e016a0fb7077136c205a8efcaec8d9c54bd901b6e434ddbea9166698b3d5e8f1463326685a35e72ea7e3e9629a9f39f546fe5810f9f7d4aa99768e330607ef24c08ca9a527582f55735a182e9bdbb99714bfb1931138f3a676b3b5de415f71267ef5ff160321f583277d73c530ef20745bf620545ddf935b54a8da4c9c7faf4d2ae063b16b2ec44b3c9c0c7798e32cecd289f7913316fb4f503037d480651061a29b7793df2a52701b350da2418f626b84ab213d88fe0e468551c13313ae92cb47aa99dc6e49a01a5ec75b28e989fece5b4a963523d4e6362e45732f9d30797abaabd9f79c00ad6426011c7db8ef9d601e9e73512a1380a21ad0c3a9d890e4d4ca29a213435b0a6c4a5e16ab827d7bd2b6e41f3474764821d1c10444ca56739f08d927dd79d950e1f5030a79f4c60717c6ae49e872f7e90b7e60e48feea06728fbbfb9ba2a79291febca4ee45f59b55462970720a122b5fec8b4a55dc3fd818960a503d6fb4f7659e7d50efdbda77f1a870a8ed2c7f4faee9d1097ac8810fbb38fe4323b4fa16827f5ff8a6587ea37dbe20747bc9cb6915e745e3ebbe72b4cb258dd47e2ea62ac7b74c8acc916b72fc1ca3081fa7173fc84d986226856f051db874c357248fbc081fe09696e1657bf17a0e43e1e523be4f578df7e3b72df934a1dfd80fb7d3fcf694129b1ff904d569411376e295c387c0803ab7030d491a3f933094c9197c98c43914d9bb535c0b72418a01994a99bf87fdf0d5aa34b38b0cc7b58e85f85fa19df17fa5910bce8f44a3198dce5fa2389a76d53ce52876f41581f858816e56bcea991ceaf9dd75f75648c2fe8bbc9ffcb3f5232eb4f648f74cf71057355c154620d4626bd893d388bda6f7d4cc8f8afcc39067712ffbf583ec971de1a546b27`

Once I have the kerberos ticket, I just have to break it with hashcat

![](images/Pasted%20image%2020241216185039.png)

`ethan : limpbizkit`

Now that I have ethan password, check the rights on bloodhound. Ethan has FDOC which has DCSync on the Domain Controller.

![](images/Pasted%20image%2020241216185646.png)

![](images/Pasted%20image%2020241216190138.png)

Now that I have the Administrator hash, I can login using evil-winrm.

`Administrator : 3dc553ce4b9fd20bd016e098d2d2fd2e`

![](images/Pasted%20image%2020241216190358.png)

Using psexec.py gives me a even higher privilege, nt authority\system.

![](images/Pasted%20image%2020241216190914.png)

And that's how I pwned **Administrator**. GG

<h1 style="background-color: green; text-align: center; color: white">TAGS</h1>

- HTB
- Sistema: Windows
- Dificultad: Medium
- Administrator
- Active directory
- SMB
- LDAP
- Netexec
- Evil-winrm
- Bloodhound
- Ftp
- Hashcat
- Kerberos
- Kereborasting
- Targetedkerberoast.py
- Secretsdump.py
- Psexec.py
