![](images/Pasted%20image%2020250412163730.png)

Open ports: 22,80

![](images/Pasted%20image%2020250412163817.png)

- The backend language is php
- It uses a Nginx web server
- There's a login and register page
- It seems to work as a personal cloud to upload files (word, exel and pdf's)

![](images/Pasted%20image%2020250412164043.png)

- I have the capability to upload my personal files inside my account

![](images/Pasted%20image%2020250412165056.png)

I tried too many hours to bypass filters in order to upload a web shell but despite my efforts it didn't work...

I tried to find a different approach and I noticed the GET parameters of the "view.php" resource:

![](images/Pasted%20image%2020250412204140.png)

At first I tried to fuzz for and LFI and after that for a SQLi... non of them worked

Then I realized that I could try to enumerate users in the web page using the parameter "username" with a wordlist, I tried to use the Burp-Intruder but it's too slow so I managed to do it with **ffuf** and based in the length of the responses I found 3 users in the website:

![](images/Pasted%20image%2020250412204642.png)

At this point I already noticed that I can verify the existence of any user this way because the difference in the responses. When a user doesn't exist, the response at attempting to read a file is "User not found":

![](images/Pasted%20image%2020250412204929.png)
![](images/Pasted%20image%2020250412205006.png)

But when a user exists, it just throws an error saying "File doesn't exist" and it shows the available files in that user's account in the response (IDOR detected):

![](images/Pasted%20image%2020250412205257.png)
![](images/Pasted%20image%2020250412205405.png)

And since amanda's account is the only one having a file in their account, I'm gonna download the "privacy.odt" file LOL.

I cannot read the odt file on my machine so I looked for an online reader to see its contents...

I found a png image that shows an email sent to amanda. There's a password in the email but it's hard to read... anyways I'm going to do my forensic tricks to see what the password is...

`amanda : arHkG7HAI68X8s1J`

I couldn't access via ssh to the machine with this creds, but I could log in with user amanda into the website and there was an administrator function to make and download a backup file with all the site's files compressed... Including a .db file LETS F\*CKING GO!

Now that I have this .db file I can enumerate and I see a table "users" with 4 users and password hashes:

![](images/Pasted%20image%2020250412230238.png)

Now I proceed to crack the hashes with john the ripper and I found another set of credentials...

`tobias : slowmotionapocalypse`

And now I accessed via ssh and got the user.txt flag gg.

<h1 style="background-color:blue; text-align: center; color: white">PRIVILEGE ESCALATION</h1>

I tried to enumerate privileged actions with "sudo -l" but this user can't execute anything with **sudo**. Second I tried to enumerate SUID binaries but there wasn't anything useful...

The third thing I tried was to enumerate local services and I saw some open ports that weren't available before, so I did a **curl** to all of them and the only one that responded with an http response was the port **8080** so I did a reverse port forwarding using ssh:

![](images/Pasted%20image%2020250412232551.png)

And now I can see a login page in my local machine:

![](images/Pasted%20image%2020250412232620.png)

Doing a little bit of research I discovered what **ISPconfig** was...

==ISPConfig es un panel de control de hosting de código abierto ampliamente utilizado para Linux, bajo licencia BSD y desarrollado por la empresa ISPConfig UG. ​ El proyecto ISPConfig lo inició en otoño de 2005 Till Brehm de la empresa alemana projektfarm GmbH.==

Now... I don't know what version is this but I found some vulnerable versions using searchsploit:

![](images/Pasted%20image%2020250412233001.png)

I think I can use this to escalate and since I don't see the **8080** process when I do a "lsof -i:8080" on the system, I guess it's being run by **root**

First I'm trying to log in with the credentials I already own and... it didn't work...

Surprisingly after a while trying I found out that the default user in **ISPconfig** is **admin**, so I just tried to login with this user and the passwords I already own and I got access with tobias' password...

`admin : slowmotionapocalypse` <- For ISPconfig only

After navigating through the admin dashboard I finally found the ISPconfig version to be "ISPConfig Version: 3.2.10p1" and doing a little research I discovered this version is vulnerable to PHP code injection:

*=="An issue was discovered in ISPConfig before 3.2.11p1. PHP code injection can be achieved in the language file editor by an admin if admin_allow_langedit is enabled."==*

Now I just have to look for the language editor (if it's enabled...)

I found the language editor but I don't know how to use it jsjsjsjs but I did a deeper research about the vulnerability and it's CVE-2023-46818... fortunately I found some automated exploits online that I'm going to try...

I downloaded the exploit from https://github.com/bipbopbup/CVE-2023-46818-python-exploit and it worked at the first try! Now I'm root:

![](images/Pasted%20image%2020250413001828.png)

And that's how I pwned Nocturnal GG

<h1 style="background-color: green; text-align: center; color: white">TAGS</h1>
- Sistema: Linux
- Dificultad: Easy
- IDOR
- Logic flaw
- ODT file
- sqlite3
- SSH reverse port forwarding
- ISPconfig
- CVE-2023-46818
