Open ports: 22, 80

![[Pasted image 20241219195915.png]]
![](images/Pasted%20image%2020241219195915.png)

+ There's a wordpress web app running in port 80
+ It's necessary to do a vhost for the domain **asucar.dl**

![[Pasted image 20241219200120.png]]
![](images/Pasted%20image%2020241219200120.png)

The first thing I did was scanning the site with WPscan

![[Pasted image 20241219200219.png]]
![](images/Pasted%20image%2020241219200219.png)

And soon I identified an interesting plugin for site-edition named **site-editor** v1.1

![[Pasted image 20241219200450.png]]
![](images/Pasted%20image%2020241219200450.png)

I looked for this plugin in searchsploit and identified a possible file containing info about the usability of a PoC

![[Pasted image 20241219200606.png]]
![](Pasted%20image%2020241219200606.png)
I took a look at the details and there was a PoC that I decided to try out in order to Read files and it worked!

![[Pasted image 20241219200713.png]]
![](images/Pasted%20image%2020241219200713.png)

And indeed it worked and I identified the user root and **curiosito**

![[Pasted image 20241219200917.png]]
![](images/Pasted%20image%2020241219200917.png)
I also found an id_rsa for user **curiosito** but is protected with a passphrase so I couldn't connect with it, but I tried to brute force the password of user **curiosito** using hydra and it worked!

![[Pasted image 20241219201131.png]]
![](images/Pasted%20image%2020241219201131.png)

`curiosito : password1`

And now that I'm in and I have a password, I tried **sudo -l** and I found out that this user may run **/usr/bin/puttygen** with sudo, as user root and with no password. So I made a little research in google about how to exploit this and these are the steps I took:

- sudo /usr/bin/puttygen -t rsa -o id_rsa -O private-openssh
- sudo -u root /usr/bin/puttygen id_rsa -o /root/.ssh/authorized_keys -O public-openssh
- chmod 600 id_rsa 
- ssh -i id_rsa root@172.17.0.2

Basically it creates a private key for an ssh connection and after that, it creates a public key based on the private one and uploads it to /root/.ssh/authorized_keys (thing that's possible thanks to running it with **sudo**)

After that I just made the connection through ssh as usual and that's all.

![[Pasted image 20241219202819.png]]
![](images/Pasted%20image%2020241219202819.png)

That's how I pwned **Asucar** GG

<h1 style="background-color: green; text-align: center; color: white">TAGS</h1>

- Sistema: Linux
- Dificultad: Medium
- Wordpress
- WPScan
- Path traversal
- LFI
- Hydra
- Puttygen
- SSH
