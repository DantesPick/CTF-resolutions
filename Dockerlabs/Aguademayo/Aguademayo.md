Open ports: 22,80

![](images/Pasted%20image%2020241221165037.png)

- Apache's default page is running as index in port 80
- There's a brainfuck encoded message at the bottom of the source code of the index
- The decoded message says "`bebeaguaqueessano`", it could be either a rabbit hole or a key
- There's an images directory found with **dirsearch**

![](images/Pasted%20image%2020241221170917.png)

I downloaded the **agua_ssh.jpg** file in order to see if there were secret data encoded but I found nothing. Then I tried connecting via ssh with user **agua** and password **bebeaguaqueessano** and it worked !

`agua : bebeaguaqueessano`

![](images/Pasted%20image%2020241221172611.png)

<h1 style="background-color: blue; text-align: center; color: white;">PRIVILEGE ESCALATION</h1>

I tried **sudo -l** and I see that I can run **bettercap** as root user with no password

![](images/Pasted%20image%2020241221172725.png)

When I run bettercap with sudo and I write the comand **?** I can see a help panel:

![](images/Pasted%20image%2020241221172916.png)

The interesting part here is that I'm capable of running a command inside bettercap, and if I ran it with **sudo**, then I'll be executing commands in root context as shown:

![](images/Pasted%20image%2020241221173123.png)

I just have to send a reverse shell to my attacker end from bettercap and the machine is pwned ! gg

![](images/Pasted%20image%2020241221174145.png)

<h1 style="background-color: green; text-align: center; color: white">TAGS</h1>

- Sistema: Linux
- Dificultad: Easy
- Bettercap
