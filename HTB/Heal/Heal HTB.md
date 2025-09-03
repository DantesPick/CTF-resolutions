Open ports: 22,80

![](images/Pasted%20image%2020241214200639.png)

* System user found: ralph@heal.htb
* There are 3 subdomains to analyze:
  - heal.htb 
  - api.heal.htb 
  - take-survey.heal.htb
* The api.heal.htb subdomain doesn't seem to contain anything interesting YET, I'll investigate further if wall encounter
* The heal.htb domain allows me to create and access my personal account to make resumes and **take-survey.heal.htb** is accesible from there
* the **take-survey.heal.htb** subdomain is supposed to be a survey upload in many languages
* I found the account ralph@heal.htb in the take-survey subdomain
* I found another login portal in the take-survey subdomain at: http://take-survey.heal.htb/index.php/admin/authentication/sa/login

After a while looking around, I found something interesting about the api.heal.htb domain:

![](images/Pasted%20image%2020241215025231.png)

It seems like this is vulnerable to LFI (CVE-2019-5418):

I didn't find much info about the vuln but it seems that I can exploit it somewhere...

![](images/Pasted%20image%2020241215025707.png)

After a deep research I found the **export as PDF** function to be vulnerable to LFI as shown in my next burp suite test:

![](images/Pasted%20image%2020241215025928.png)

I found there are 3 users in the system:

* root
* ralph
* ron

I guess I have to pwn the user ralph (since he's the administrator of the limesurvey site)

After a little research I found out that when Ruby on Rails is used, a database configuration file is created on the route /config/database.yml, so I try to read this file with the LFI and burp:

![](images/Pasted%20image%2020241215102902.png)

![](images/Pasted%20image%2020241215103028.png)

Now Im trying to read the sqlite file for development:

![](images/Pasted%20image%2020241215103818.png)

I found a hash for user ralph !

`ralph : $2a$12$dUZ/O7KJT3.zE4TOK8p4RuxH3t.Bz45DSr7A94VLvY9SWx1GCSZnG`

I broke the hash with john:

`ralph : 147258369`

I tried to connect to heal.htb with user ralph and his password but I couldn't (that wasn't the password), instead I could login into ralph@heal.htb limesurvey account and now I have a version number that has a vulnerability:

![](images/Pasted%20image%2020241215104632.png)

I didn't find any useful CVE but I found out that there's an utility to upload and install plugins, and I can use it to install a malicious plugin of a web shell, which I did instantly

References at: https://github.com/p0dalirius/LimeSurvey-webshell-plugin

![](images/Pasted%20image%2020241215112525.png)

And now I have a fully functional reverse shell on my attacker end

<h1 style="background-color: blue; text-align: center; color: gray;">From www-data to another user</h1>

Digging a little bit in the system I found this file which has PostgreSQL credentials at "**/var/www/limesurvey/application/config**"

![](images/Pasted%20image%2020241215113027.png)

`db_user : AdmiDi0_pA$$w0rd`

I connected to the database survey to see if I could use something and I did...
There are hashed credentials for user ralph in the **lime_users** table inside the **survey** db:

`ralph : $2y$10$qMS2Rbu5NXKCPI5i6rjQPexhhJk33kv3KNt4uNjJ5XEvV9hv.om/C`

Unfortunately, the last password hash represents the same password I already have of user ralph in limesurvey... but I got something interesting that I don't know why I didn't try before...

the password found for the postgre db is reused by user **ron** to connect via ssh. Now I have more attacking surface and I got the user flag...

<h1 style="background-color: blue; text-align: center; color: gray">PRIVILEGE ESCALATION</h1>

The first thing I did was enumerating sudo privileges with **sudo -l** but I wasn't capable to do anything. Then I tried enumerating local services running with **netsat -tuln | grep LISTEN** and I found and interesting one on port 8500, then I reconnect via ssh to do a reverse port forwarding to that service and I see what we got here...

![](images/Pasted%20image%2020241215123747.png)

It seems to be a kind of service monitoring... but the important part is this:

![](images/Pasted%20image%2020241215123821.png)

The service's name is Consul and its version is 1.19.2

I found this version of Consul being vulnerable to many different things in internet but I found an RCE python exploit in the Exploit database with **searchsploit**

![](images/Pasted%20image%2020241215124034.png)

I didn't think it would work... but since as a hacker I have to try everything I gave it a chance and it surprised me at the first try:

![](images/Pasted%20image%2020241215124246.png)

Well... this was an easy machine indeed...
GG prieto

<h1 style="background-color: green; text-align: center; color: white">TAGS</h1>

- Path Traversal / Directory Traversal
- Ruby on Rails
- CVE-2019-5418
- john
- limesurvey
- PostgreSQL
- Consul
