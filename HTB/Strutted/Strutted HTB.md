![](images/Pasted%20image%2020250501021222.png)

Open ports: 22,80

![](images/Pasted%20image%2020250501021520.png)

- There's an http service at port 80
- The service is applying virtual hosting to strutted.htb
- The backend language seems to be Java
- There are upload and download functions in the web page

The download function by default downloaded a "struttled.zip" file which I decompressed.
The decompressed info has some files, there's a "tomcat-user.xml" file which has credentials, but for the moment Idk for what...

`admin : skqKY6360z!Y`

Inside the web page there's a "download" functionality, I used it to download the **strutted** project and analyze a little closer what kind of technologies does it use. After a while enumerating the project I found out that it uses **struts2 6.3.0.1** which appears to have a vulnerability...

![](images/Pasted%20image%2020250608194718.png)

==Apache Struts 2 is an open-source web application framework for developing Java EE web applications. It uses and extends the Java Servlet API to encourage developers to adopt a model–view–controller architecture.==

At this point it's pretty obvious that this is a java application.

I discovered this version of struts2 to be vulnerable to **CVE-2024-53677** which consists in a flaw inside the file upload logic.

==File upload logic in Apache Struts is flawed. An attacker can manipulate file upload params to enable paths traversal and under some circumstances this can lead to uploading a malicious file which can be used to perform Remote Code Execution. This issue affects Apache Struts: from 2.0.0 before 6.4.0.==

Now I'll try to exploit this vulnerability manually using burp-suite, and after I fully understand how it works I can create an automated exploit with python...

After some time trying I found out how do I have to craft the requests to exploit this vulnerability:

![](images/Pasted%20image%2020250608205643.png)

Let me explain...

This vulnerability consists in the capacity of accessing some properties of values in the stack. Struts2 takes the user input (in this case an "image") and introduces this object in the stack, but an attacker can use write "top.UploadFilename" to change the name of the file uploaded once it's inside the backend server. "top" makes reference to the top-level object in the stack, in this case it's the "action" object (which manages the request and it's the top level object), and "UploadFilename" is a class method that due to the nature of the vulnerability can be manipulated by the user to change the name of the file in the server.

Once I exploited this vulnerability I was able to upload a jsp web shell and gain access with the **busybox** reverse-shell payload as shown:

![](images/Pasted%20image%2020250614132218.png)

It's worth to mention that once I exploited the vulnerability manually I created an automated and custom exploit for it (the one shown in the image)

A seen I got initial access as "tomcat" which is not a system user, it's the struts' user but I can enumerate a little bit to see how can I possibly escalate to user **james**

![](images/Pasted%20image%2020250614132518.png)

After a while enumerating I found a password in the path "**/var/lib/tomcat9/conf/tomcat-users.xml**" 

![](images/Pasted%20image%2020250614143900.png)

It doesn't come with a user and I couldn't switch to james user using **su** but I tried to login via ssh and it worked, now I'm user james and I got the user flag:

![](images/Pasted%20image%2020250614144712.png)

<h1 style="background-color: red; text-align:center; color: white">PRIVILEGE ESCALATION</h1>

This user is particularly important because I can execute **tcpdump** with sudo privileges and I can potentially use this to escalate to root...

![](images/Pasted%20image%2020250614144857.png)

After a while researching I found that there's a potential way to escalate using tcpdump in the **GTFobins** website.

![](images/Pasted%20image%2020250614145104.png)

Lets put it into practice!!!

I tried to inject the SUID binary into the **bash** with this method and it worked! now I'm root

![](images/Pasted%20image%2020250614145916.png)

And that's how I pwned Strutted gg

<h1 style="background-color: green; text-align:center; color: white">TAGS</h1>
- Sistema: Linux
- Dificultad: Medium
- java
- tomcat
- struts
- CVE-2024-53677
- gtfobins
- tcpdump
