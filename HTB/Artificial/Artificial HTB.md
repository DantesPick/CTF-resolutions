![](images/Pasted%20image%2020250623205423.png)

Open ports: 22,80

![](images/Pasted%20image%2020250623205628.png)

- There's a Nginx web server
- There's a vhost applying "artificial.htb"
- There's a functionality to download bot a "requirements.txt" and a "dockerfile"... could this mean something?
- There's a functionality to upload files (not tested yet)

I downloaded the dockerfile and the requirements.txt and I noticed that this uses the python library "tensorflow" version 2.13.1

![](images/Pasted%20image%2020250626155103.png)

it is shown also in requirements.txt:

![](images/Pasted%20image%2020250626155129.png)

I found some CVE's but non of them worked, at the end I discovered a 2025 CVE that looks promising...

https://splint.gitbook.io/cyberblog/security-research/tensorflow-remote-code-execution-with-malicious-model

It seems promising so I'll create a .h5 model to upload and run and I'll see if the command I put there is executed, first I set a "curl" to my machine as command to see if there was RCE

![](images/Pasted%20image%2020250626155506.png)

And I got RCE! 

![](images/Pasted%20image%2020250628074203.png)

Once I got the RCE it's time to get a shell...

<h3>DOCKER PREPARATION</h3>

I had 2 ways to prepare a malicious model, either downloading tensorflow and all of it's dependencies (not recommendable for my system) or running a docker container to build the model... I opted for the second choice and I prepared the docker environment...

Using the dockerfile downloaded from the **artificial** website I built the container

![](images/Pasted%20image%2020250628144438.png)

Then I ran a shell into the container this way

![](images/Pasted%20image%2020250628144521.png)

Then I started to craft the malicious model that would give me the reverse shell, I need python3.8-11 for this in order to work and that's why I couldn't do it in my attacker machine (kali) at the beginning (I have python3.13).

![](images/Pasted%20image%2020250628145322.png)

Then I just copied the malicious model to my kali machine and I'm gonna use it to upload into the target machine and trigger a reverse shell

![](images/Pasted%20image%2020250628145542.png)

And I got the shell!!!

![](images/Pasted%20image%2020250628152955.png)

I tried some things to enumerate escalate my privileges but it didn't work until I discovered a sqlite3 database with credentials on it under the directory /home/app/app/instances/users.db where I found some hashes ready to be cracked...

![](images/Pasted%20image%2020250628153245.png)

And since there's a user in the system named "gael" I think I know which one to crack first...

And from my "hashes" file I could crack 2 hashes, lets go!

![](images/Pasted%20image%2020250628153716.png)

`gael:mattp005numbertwo`

Once inside and with the valid credentials I can already do a reverse port forwarding to an http service that was running on port 9898...

I got the user flag and created the reverse port forwarding at the same time..

![](images/Pasted%20image%2020250629025600.png)

<h1 style="background-color: red; text-align: center; color: white">PRIVILEGE ESCALATION</h1>

And now I can see this panel on my localhost:9898

![](images/Pasted%20image%2020250629025639.png)

But it seems I need credentials and the ones I already own doesn't work here so I think I have to enumerate something in the system. Fortunately I noticed **gael** user is a member of the **sysadm** group which is a not default one so I enumerated resources in the system that are part of this group and I only found one under the path /var/backups/backrest_backup.tar.gz and I transfered it to my attacker machine to see it.

At first I didn't find anything but after I looked for the specific word "passw" I found more credential which I presume are for the web portal...

![](images/Pasted%20image%2020250629030152.png)

Now I have an user and an encrypted password, when I try to identify the password string I noticed this is base64 encoded and once I decoded it I found out that this is a **bcrypt** hash

`backrest_root:$2a$10$cVGIy9VMXQd0gM5ginCmjei2kZR/ACMMkSsspbRutYP58EBZz/0QO`

I can try to break this hash with **john** which I did successfully:

![](images/Pasted%20image%2020250629030521.png)

Backrest credentials  
`backrest_root:!@#$%^`

Now I can access to the **Backrest** site on my port 9898 and see what I have here...

Doing some research I found the github public repository of Backrest in order to see what was this about and I discovered this is an open source project to do backups

==Backrest is a web-accessible backup solution built on top of restic. Backrest provides a WebUI which wraps the restic CLI and makes it easy to create repos, browse snapshots, and restore files. Additionally, Backrest can run in the background and take an opinionated approach to scheduling snapshots and orchestrating repo health operations.==

And after navigating a little bit in the Web GUI I found out that it's possible to execute commands here via a restic repo, which I don't know how to do but I asked my friend chatGPT jsjsjs

First I created a repo named "hacked" with the following features:

![](images/Pasted%20image%2020250629031209.png)

Then I created a **plan** with the following features:

![](images/Pasted%20image%2020250629031312.png)

And then I ran it to create the backup under the /root directory...

![](images/Pasted%20image%2020250629031359.png)

Now I'm able to execute commands in the system as root using the GUI the following way...

First I identified the snapshot containing the backup of the /root directory

![](images/Pasted%20image%2020250629031511.png)

Now that I know what snapshot's id is this I can use it to enumerate the /root directory with the "dump" command, including the contents of the hidden directory /root/.ssh:

![](images/Pasted%20image%2020250629031705.png)

And gg! with this private key I can now log in as root via ssh in the server

![](images/Pasted%20image%2020250629031805.png)

And that's how I pwned **Artificial**

<h1 style="background-color: green; text-align: center; color: white">TAGS</h1>

- Sistema: Linux
- Dificultad: Easy
- Docker
- Dockerfile
- Tensorflow
- john
- md5
- ssh reverse-port forwarding
- Backrest
- bcrypt
- Restic
