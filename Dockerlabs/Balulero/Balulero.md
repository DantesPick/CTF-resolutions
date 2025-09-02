Open ports: 22,80

![](images/Pasted%20image%2020241219165551.png)

The port 80 is a simple web page:

![](images/Pasted%20image%2020241219174911.png)

Theres a .js resource named inside the source code of the page named **script.js**, which leads to its contents and there's a secret comment which seems to lead to ssh credentials:

![](images/Pasted%20image%2020241219175128.png)

So I tried going to the directory **/.env_de_baluchingon** and there were the creds for an ssh connection as user **balu**

<h1 style="background-color: blue; text-align: center; color: white;">PRIVILEGE ESCALATION</h1>

Once inside I discovered I could run php as user **chocolate** 

![](images/Pasted%20image%2020241219175703.png)

and I looked for an easy way to exploit this in GTFOBins, which led me to the followind payload:

![](Pasted%20image%2020241219175819.png)

I just had to modify it a little bit since the user I need to pivot is chocolate, resulting this payload:

`CMD="/bin/sh"`
`sudo -u chocolate php -r "system('$CMD');"`

And this way I escalated to user **chocolate**.

Now, as user chocolate, I tried to do **sudo -l** to list privileges but I had no password for this user lol. Next thing I tried was to do a "**ps aux**" in order to check running processes and I found an interesting one running by **root**:

![](images/Pasted%20image%2020241219180302.png)

This seems to be a oneliner to set up the apache web server with its default configuration, the ssh service and a script located in **/opt/script**

The last one was potentially the way I have to escalate to root user and I found out that it's a test script written in php, which I was owner so I could modify it freely.

I edited it to write a php payload for a reverse shell inside and receive it on port 4445 with netcat.

![](images/Pasted%20image%2020241219180743.png)
And that's how I got root access and pwned **Balulero** gg.

<h1 style="background-color: green; text-align: center; color: white;">TAGS</h1>

- Sistema: Linux
- Dificultad: Easy
- php
