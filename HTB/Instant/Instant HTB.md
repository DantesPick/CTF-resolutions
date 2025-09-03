Open ports: 22,80

![](images/Pasted%20image%2020241018015737.png)

* The Instant web page seems very simple
* There are neither directories nor subdomains visible to wfuzz or dirsearch
* The web app offers an android apk to download, lets analyze it

I extracted all the data of the downloaded android apk with **apktool** using "**`apktool -d instant.apk`**"

After I extracted all the information and files assembling the apk, I used discovery commands to look for any credentials or config file, and I discovered an interesting file of network security configuration with "**`find . -name \*conf\*`**"

![](images/Pasted%20image%2020241018020428.png)  

which has other two subdomains I now have to add to the hosts file on my kali linux

![](images/Pasted%20image%2020241018020524.png)

The subdomain **swagger-ui.instant.htb** contains the plain text directories to some api's, among them, there're login and register api. Let's try them out!

![](images/Pasted%20image%2020241018223606.png)

Y found the apis work indeed and I played with them a little bit using **curl**, overall with the login and register api but I didn't find anything interesting.

![](images/Pasted%20image%2020241018232702.png)


Soon I realized that I needed admin privileges in the app in order to use most of the apis and I could figure out that the way the app validates either you're admin or not is with an Admin token. Every user has an Authorization token but obviously, mine didn't work.

Since I needed the token or the admin password I tried to go steps back to the extracted android apk file and try to find a clue of either the admin password or token...and I had good luck.

![](images/Pasted%20image%2020241018232949.png)  
![](images/Pasted%20image%2020241018233151.png)  
Now I am almighty god and I can proceed with the privileged apis...

I discovered the api "**/api/v1/admin/read/log"** to be vulnerable to LFI, so I tried to read the **id_rsa** file to connect via ssh by using the admin token and it worked.

![](images/Pasted%20image%2020241018233510.png)  

The only problem here was the format... Indeed I had to restructure the id_rsa file manually and reset its privileges so I can connect the the user but after that there was no issue, and I got access to the system as user **==shirohige==** (weird name), and with it I got the user flag!



Diving into the machine with linpeas I found some interesting information, like the "**mywallet**" app running locally at 8888 and an admin user for it (with its password hash)  
`instantAdmin : 600000$I5bFyb0ZzD69pNX8$e9e4ea5c280e0766612295ab9bff32e5fa1de8f6cbb6586fab7ab7bc762bd978`

I tried to break the hash but it was useless and I'm almost sure the password from before was a rabbit hole.

But I found and interesting directory of backups at "/opt/backups" which contains a sessions file of SolarPutty. I couldn't read it, and I didn't know what it was but doing a little of research I found out that **SolarPutty is an alternative for remote connections and the session (.dat) files have the encrypted data of the connections (There's a username and password encrypted there)**.

I found a SolarPutty decryptor on github by VoidSec but I couldn't make it work either on linux or windows so I tried to look for another repo and I found an alternative decryptor by xHacka made in python. Since the other one was made in C# I definitely decided to go for the python one.

The syntax for the decryptor is very simple '**python3 Decryptor.py <file.dat> <password/wordlist>**' 

Since I didn't have any password for the encrypted file I decided to use the rockyou.txt wordlist and I found a match.

The password for the encrypted session file is "estrella":

![](images/Pasted%20image%2020241019144257.png)  

From now I can already see a password and interesting data from the session file but since I didn't like how the output was printed, I looked for a way to "beautify" it with tails and jq:

![](images/Pasted%20image%2020241019144633.png)  

And now I can access to the root user and get the root flag.  
GG!

![](images/Pasted%20image%2020241019145912.png)



<h1 style="background-color: green; text-align: center; color: white">TAGS</h1>

- Sistema: Linux
- Dificultad: Medium
- Android
- Apktool
- Api
- curl
- SolarPutty
