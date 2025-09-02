Open ports: 22,80

![](images/Pasted%20image%2020250115115455.png)

* I found a directory /uploads which has no data inside
* I found a resource /problems.php inside the root directory
* The resource /problems.php looks like the main apache page (in the source code as well)

Since it's a .php resource I'm gonna try PARAMETER FUZZING with ffuf

* After some minutes of fuzzing I found that the parameter "backdoor" is valid for the resource /problems.php
* And after more time of fuzzing and using the wordlist at "/usr/share/seclists/Fuzzing/LFI/LFI-gracefulsecurity-linux.txt" I found out that I can read files of the system using the parameter backdoor

![](images/Pasted%20image%2020250115223858.png)

After discovering this LFI vulnerability I decided to try my first Log Poisoning technique, and I'm a little nervous. What I did was the next...

1. I captured a request to http://172.17.0.2/problems.php with burp suite
2. Then I modified the "User-Agent" header to inject php code
3. After modifying the Header and sending the request, I've already poisoned the **access.log** file and when I access it through the LFI it should be executed
4. I set the port 4444 as listener and a temp server with python to upload the web-shell
5. I accessed the path /var/log/apache2/access.log to execute the payload and upload a malicious web-shell to the /uploads directory
6. I visited the /uploads directory and clicked the malicious web-shell to send me a reverse-shell

![](images/Pasted%20image%2020250117214203.png)
![](images/Pasted%20image%2020250117214310.png)
![](images/Pasted%20image%2020250117214741.png)
![](images/Pasted%20image%2020250117214934.png)
![](images/Pasted%20image%2020250117215056.png)
![](images/Pasted%20image%2020250117215140.png)

![](images/Pasted%20image%2020250117215331.png)

After researching a little bit inside the /var/www/html directory, I notices an unusual file named "antiguo_y_fuerte.txt" which had a message revealing info of a system password:

![](images/Pasted%20image%2020250117220329.png)

The message says: "Es imposible que me acuerde de la pass es inhackeable pero se que la tenpo en el mismo fichero desde fa 24 anys. trobala buscala "

It seems to be a mixture between Spanish and  Catalan but thx to ChatGPT I could translate it and it says: "Es imposible que me acuerde de la contraseña, es inhackeable, pero sé que la tengo en el mismo fichero desde hace 24 años. Encuéntrala, búscala." 

And then I looked for this file using **find** with a special filter of time (-mtime +8760, which indicates over 8760 days), and I found the file containing the password!

`carlos : pinguinochocolatero`

And now I'm user carlos!

<h1 style="background-color: orange; text-align: center; color: white">PRIVILEGE ESCALATION</h1>

After analyzing the home directory of user "carlos" I realized that almost all the directories in there where empty, but there was one of them which had a hidden .jpg file named **.toor.jpg**

The directory was **carpeta55** and I managed to download the .jpg hidden file to analyze it locally:

After extracting metadata with **exiftool** I found out one of the features had an unusual value and I tried it as a password for user root, and lottery !

![](images/Pasted%20image%2020250117225000.png)

`root : pingui1730`

And that's how I pwned **Veneno**

<h1 style="background-color: green; text-align: center; color: white">TAGS</h1>

* Sistema: Linux
* Dificultad: Medium
* Apache
* Log poisoning
* LFI
* php
* find
* exiftool
