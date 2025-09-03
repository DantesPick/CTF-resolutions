![](images/Pasted%20image%2020250322142337.png)

Open ports: 22,5000

![](images/Pasted%20image%2020250322142355.png)

* Port 5000 is running an http service via Gunicorn 20.0.4 (Python code editor)
* Port 22 is usual ssh (updated and not vulnerable)
* Once I visited the site I noticed a python code editor and the first thing I wana try is injecting a python payload from "Revshells"
*  There are a "register" and a "login" panel, I'm trying those second
* There's a "save" functionality (Posible LFI ?)

`code = bytearray(b'\x65\x76\x61\x6c')`
`func = globals()[code.decode()]`
`payload = "print('bypass exito')"`
`func(payload)`

I tried the above python code but despite It bypassed the filters it didn't worked...

After hours trying to get a reverse shell I stopped trying because the filter is very powerful and I started trying another solutions. After asking chatGPT what else should I try it answered that I should do this lines:

`print(dir())`
`print(globals().keys())`

==print(dir()):== Muestra una lista de nombres definidos actualmente en el scope local, como variables, funciones, clases, etc.

==print(globals().keys()):== Muestra todas las variables y funciones disponibles en el scope global, o sea, lo que está cargado en el entorno principal del programa, incluyendo módulos importados, clases, funciones, etc.

And just after I tried these I got the following output:

![](images/Pasted%20image%2020250405134615.png)

I discovered I have access to the object **db** which is an instance of the module **SQLAlchemy** in Flask, It is also the object keeping the connection the the local database.

On the other hand I have access to the model/class **User**.

Doing some research I found out that **Models** in the context of **SQLAlchemy** using Flask, are meant to represent and interact with tables inside databases without knowing SQL language, meaning that there's a table named **Users** which is accessible to me.

Once I figured out the last, next thing I tried is enumerating the attributes (columns) of the table so I can later filter the columns that are of my highest interest:

![](images/Pasted%20image%2020250405141134.png)

![](images/Pasted%20image%2020250405141159.png)

<div></div>

Now that I know the table and columns I can dump the contents of the table doing a targeted selection:

![](images/Pasted%20image%2020250405141627.png)
![](images/Pasted%20image%2020250405141729.png)

The other option was dumping the full table without knowing the columns but this could be inefficient since there could be lots of columns in a table that aren't of interest to me, and also garbage data from the SQLAlchemy library:

![](images/Pasted%20image%2020250405142230.png)

![](images/Pasted%20image%2020250405142318.png)

==Note: I noticed the user '111' was deleted in this last one so I think that was another hacker's account that I'm not going to consider LOL==

I just put that output into json beautifier so I can read it better:

![](images/Pasted%20image%2020250405143330.png)

`development : 759b74ce43947f5f4c91aeddc3e5bad3`
`martin : 3de6f30c4a09c27fc71932bfc68474be`

Now it's time to crack the hashes using either john or hashcat...

![](images/Pasted%20image%2020250405144017.png)

Got it!

`development : development`
`martin : nafeelswordsmaster`

And now we see that user **martin** has a valid connection for ssh:

![](images/Pasted%20image%2020250405144548.png)

Once inside as user **martin** I don't see the user flag anywhere...
I thought this was a docker container but the network interface doesn't correspond to it so my secondary guess is that the user flag is under the **app-production** user's directory... which is weird in my opinion...

The first thing I did is "sudo -l" to list sudo capabilities as **martin** and I saw there was an interesting bash script named **backy.sh** which I could run as sudo with no password (I don't really need it to be with no password since I already know the password for user **martin**), so I decided to take a look at it...

![](images/Pasted%20image%2020250406021644.png)

![](images/Pasted%20image%2020250406022517.png)

I understand this bash script as a general idea is a "filter" before passing a json file to the REAL backy program. This limits the backup of files to the ones under the /home and the /var directories.

Right below the **updated_json** variable rebuilds the json file and uses **jq** to delete the traversal sequences "../", the problem here relies in this line...

Since **jq** is looking for exact matches for "../" this can be easily bypassed injecting extra dots and dashes "....//", this way the "new" json file will be rebuild with traversal sequences indicated for the directories to backup and this means that I can ESCAPE from the rule of doing a backup ONLY from /home and /var by leaving the following sequence:

* /home/....//root -> /home/../root
or
* /var/....//root -> /var/../root

Now that I found the flaw in the filter I must put it into practice. Right in the home directory of user **martin** there's another "backup" directory and there's an example of a json file I can use to test how this process would work:

![](images/Pasted%20image%2020250406024408.png)

I see the destination path, the directories to archive and an "exclude" rule that I want to erase because I want to backup all the files and directories under /root. I just need to modify this json format just a little bit...

I created another json file in the /home directory of user **martin** named "test.json", it contains the following modified data:

![](images/Pasted%20image%2020250406025504.png)

* First I cut the last "backups" directory just because I want the backup to be stored in my CURRENT directory (the home directory of my user **martin**)
* Second I modified the directory to backup and injected the traversal sequences (including the extra dots and the extra dash to trick the filter)
* And third I deleted the "exclude" section because I don't want to exclude any file or directory

Now it's time to test it, I'm going to run the script "backy.sh" as sudo using this new "test.json" file and see what happens...

![](images/Pasted%20image%2020250406030100.png)

Surprisingly there was no error, the filter didn't stop my traversal sequence and now I have the resulting backup in my CURRENT working directory. If everything went as planned, the entire /root directory should be stored inside that compressed file, I just downloaded it to my local machine to decompress it and see whats inside...

![](images/Pasted%20image%2020250406030528.png)

The resulting decompression was another compressed file LOL
I just decompress it again

![](images/Pasted%20image%2020250406030713.png)

And lottery, I have an entire copy of the root directory of the machine with the root.txt flag that I can read and now upload, but that's not all...

There's also a hidden .ssh directory with an "id_rsa" file for a remote connection as root:

![](images/Pasted%20image%2020250406030927.png)

Now I can also take the user.txt flag, since I was missing that LOL

![](images/Pasted%20image%2020250406031124.png)

And that's how I fully pwned Code. GG

<h1 style="background-color: green; text-align: center; color: white">TAGS</h1>

* Code
* Sistema: Linux
* Dificultad: Easy
* Python
* Globals
* SQLAlchemy
* jq
* john
* hydra
* backy
* path traversal
* bash
* 7z
* tar
