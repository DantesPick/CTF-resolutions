![](images/Pasted%20image%2020250128003708.png)

Open ports: 22,80,1883,5672,8161,38331,61613,61614,61616

![](images/Pasted%20image%2020250128004103.png)

I noticed the server is running a web application on port 80 but I can't access since I need a password to do so.

I noticed by the scan that the machine is also running **Apache ActiveMQ** and since I don't know that technology I did a little research about it and I found default access credentials. I tried to access with the default credentials and I'm in! gg

`admin : admin`

Once inside, I got more information about **activeMQ** and its version, which after some research I found out to be vulnerable to a **deserialization attack** (CVE-2023-46604)

![](images/Pasted%20image%2020250130194338.png)

As usual I looked for an exploit via github and I found the perfect one at https://github.com/evkl1d/CVE-2023-46604. The last exploit is written in python and it's perfect for our purposes. I won an instant reverse shell after running it once.

![](images/Pasted%20image%2020250130194720.png)
![](images/Pasted%20image%2020250130194804.png)

After serving the malicious "poc.xml" and executing the exploit I gained initial access to the machine as user **activemq**:

![](images/Pasted%20image%2020250130194919.png)

<h1 style="background-color: green; text-align: center; color: white;">PRIVILEGE ESCALATION</h1>

After doing a "console treatment" I typed **sudo -l** in order to see if I was able to execute any command as sudo and I found out that I can run **nginx** as sudo without the need of any password:

![](images/Pasted%20image%2020250130195519.png)

This basically means that I can preload a malicious nginx configuration while running the command with sudo and, with this configuration I can enable the file updating via method PUT...

The idea is to enable the method PUT over this new service I set up with the nginx configuration file, and then introduce a public ssh key into the "authorized_keys" under the .ssh directory that I create either on my attacker end or in the Target machine as the unprivileged user, and after that I'll be able to connect via ssh as user root...

The configuration file I created has the following structure:

![](images/Pasted%20image%2020250130202807.png)

Once I created the config file named **pwned.conf** I ran a new service under this configuration with command "sudo nginx -c /tmp/pwned.conf" and now I can access to this service with the directory listing active:

![](images/Pasted%20image%2020250130203755.png)

From now I can already see the flag... but lets di this clean. On the compromised machine I created a pair of ssh keys using **ssh-keygen** for user **activemq**, then I went to the new /home/activemq/.ssh directory and from there I executed a request with curl using the PUT method to upload my public key "id_rsa.pub" to the "authorized_keys" of the root user like this:

![](images/Pasted%20image%2020250130204050.png)

Now I can see by directory listing that my key has already been uploaded correctly...

![](images/Pasted%20image%2020250130204144.png)

And now it's time to pwn this box and finally get the root flag by using an ssh usual connection:

![](images/Pasted%20image%2020250130204535.png)

And that's how I pwned **Broker**

<h1 style="background-color: green; text-align: center; color: white">TAGS</h1>

- HTB
- Sistema: Linux
- Dificultad: Easy
- ActiveMQ
- Password guessing
- CVE-2023-46604
- Nginx
- ssh-keygen
