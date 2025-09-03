
![](images/Pasted%20image%2020241213214527.png)

Open ports: 22,80

![](images/Pasted%20image%2020241213214750.png)

* The running website on port 80 seems to be a blog of different computing-related topics
* The technologies used include:

![](images/Pasted%20image%2020241213215933.png)

* This version of Ghost is vulnerable to CVE-2023-40028 (File upload / File read)

In order to exploit the last CVE I have to be authenticated and capable of uploading posts, but since that's not possible YET, I'm gonna continue looking mainly for credentials and a login portal

After enumerating directories with **dirsearch** I found a robots.txt file which contempletes the directory ==/ghost/== in it, and after accessing I was redirected to a login portal:

![](images/Pasted%20image%2020241213222059.png)

* After enumerating with **wfuzz** I found another subdomain named "dev.linkvortex.htb" which seems to be an unfinished site, I'll try enumerating directories there
* I found an exposed .git directory, which I used to dump the entire repository locally but nothing interesting was found in the repository YET
* Also I found the user "admin@linkvortex.htb" exists in the BitByBit system, I just have to find a password
* After a lot of research into the .git repository I found a password that worked to login with the admin user. (==Me costó un chingo encontrar esa contraseña kbron==)

`python3 git_dumper.py "http://dev.linkvortex.htb/.git" /home/ENANO/Desktop/HTB/LinkVortex/content/git-dump`

What I did to find this password was:

`find . -iname '*authentication*' | xargs cat | grep -i password`

This way I could enumerate files with the word "authentication" and pipe them to read their contents, after that I piped them again to filter by the word "password" and I found the valid password for admin@linkvortex.htb among some others:

![](images/Pasted%20image%2020241214174552.png)

Seems like this password was found in the file:

==/ghost/core/test/regression/api/admin/authentication.test.js==

`admin@linkvortex.htb : OctopiFociPilfer45`

Once I got the valid credentials it's time to exploit CVE-2023-40028

![](images/Pasted%20image%2020241214180423.png)

Now I noticed an interesting file back in the .git repo named "Dockerfile.ghost" and its contents reveal the complete path to the production-config file:

![](images/Pasted%20image%2020241214180718.png)

And lottery !
I think I got a user and a password for an ssh connection:

![](images/Pasted%20image%2020241214180852.png)

`bob : fibber-talented-worth`

![](images/Pasted%20image%2020241214181105.png)

==PRIVILEGE ESCALATTION==

User's bob is capable of executing **/opt/ghost/clean_symlink.sh** as **sudo** with no password. This script checks the reliability of symlinks in order to remove them or move them to the quarantine path... 

Thing here is that this can be vulnerable to read files as **sudo** if the security check is bypassed (which can be done easily by symlinking another symlink).

Here I created a bash exploit locally to escalate my privileges using this logic:

![](images/Pasted%20image%2020241214194235.png)

![](images/Pasted%20image%2020241214194322.png)

And that's how I pwned LinkVortex. GG!

<h1 style="background-color: green; text-align: center; color: white;">TAGS</h1>

- Sistema: Linux
- Dificultad: Easy
- Ghost
- find
- git-dumper
- CVE-2023-40028
- Dockerfile.ghost
- symlink
