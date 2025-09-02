Open ports: 22,80,8080

![Pasted image 20240917093808](assets/Pasted%20image%2020240917093808.png)

* Caption login portal at http://caption.htb
* A GitBucket panel at http://10.10.11.33:8080 (I have to authenticate)
* I did some basic enumeration with dirsearch but I got nothing interesting

![Pasted image 20240917102437](assets/Pasted%20image%2020240917102437.png)


# ***==EXPLOTATION==***

The firts thing I tried is to log in into 10.10.11.33:8080 using the GitBucket default credentials I saw in internet and it worked!

root:root

Once inside it took me a little while to find out what to do, it seems similar to a git repository.
After a few minutes of research I found an SQL panel at: http://10.10.11.33:8080/admin/dbviewer

The first thing I tried here is the basics of SQL injections but they didn't seemed to work. I did a little research through internet and found that if I was able to execute java code through SQL queries, then I could trigger RCE and I found this payload to create an alias into de DB named "SHELLEXEC", after creating the alias I'd be possible to execute commands in the machine: 

CREATE ALIAS SHELLEXEC AS `$$ String shellexec(String cmd) throws java.io.IOExcetion { java.util.Scanner s = new java.util.Scanner(Runtime.getRuntime().exec(cmd).getInputStream()).useDelimiter("\\A"); return s.hasNext() ? s.next() : ""; }$$`;

CALL SHELLEXEC('whoami');

I retrieved the user.txt flag:
5100dd94aa6d99ff2b15622404ac357a

and I also retrieved the id_ecdsa key located in the .ssh/ directory.

==***PRIVELEGE ESCALATION***==

I guess that was an unintended path since it was pretty easy for a "hard" machine to pwn...

All I had to do is to enumerate SUID binaries and I found an interesting one: /usr/bin/bash

Since it's not usual to see the bash bin as SUID I decided to check it out with GTFOBINS and certainty there was an easy way to escalate to root by using that bin.

I just used the payload:

´´´
install -m =xs $(which bash) .
./bash -p
´´´

and all I knew after that is that I was root already

![Pasted image 20240917123948](assets/Pasted%20image%2020240917123948.png)

***==CONCLUSION:==***

I'm sure that was NOT the intended path to escalate privileges since there was another user "ruth" (whom I guess I should I have pivoted to before getting root),  but since this is a seasonal machine and there's no writeup yet I'm gonna wait to know which was the real intended path

<h1 style="background-color: green; text-align: center; color: white;">TAGS</h1>

- Sistema: Linux
- Dificultad: Hard
- SSH
- GitBucket
- SQL panel
- Shellexec
- java
- SUID
