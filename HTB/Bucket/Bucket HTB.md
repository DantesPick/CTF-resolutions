![](images/Pasted%20image%2020250418151915.png)

Open ports: 22,80

![](images/Pasted%20image%2020250418152023.png)

- Port 80 is serving a http service with apache
- There's another subdomian s3.bucket.htb
- I found a directory /shell but it gets me redirected

After doing a little research I discovered this is a S3 instance of AWS, and the site that I get when looking for the /shell directory is the docker instance:

![](images/Pasted%20image%2020250418232109.png)

The port 4566 is the default port for running "LocalStack"

==**LocalStack** is a cloud service emulator that runs in a single container on your laptop or in your CI environment. With LocalStack, you can run your AWS applications or Lambdas entirely on your local machine without connecting to a remote cloud provider! Whether you are testing complex CDK applications or Terraform configurations, or just beginning to learn about AWS services, LocalStack helps speed up and simplify your testing and development workflow.==

I had to install **awscli** to connect to the container (or at least trying to do so), but I got the following error:

![](images/Pasted%20image%2020250418232616.png)

Seems like I have to configure a set of credentials to access but since I don't have any I'll try to configure test credentials and see how it responds.

![](images/Pasted%20image%2020250418232916.png)

Now that I configured test credentials, I can list if there's any bucket available and also I fixed the URL I was using in the command since I got an "Could not connect to the endpoint URL" error:

![](images/Pasted%20image%2020250418233516.png)

And I found a bucket named **adserver**, I'm gonna search for more data...

Doing some enumeration I found the resources of the main web application, meaning that maybe I can upload a file to this bucket and then access it to gain access to the machine.

![](images/Pasted%20image%2020250418233809.png)

I asked chatgpt how to upload a php file (apache runs php by default so I guessed that it should work). The test file only contains the **phpinfo** function to see if a file containing the php info appeared and it did...

![](images/Pasted%20image%2020250418235509.png)

![](images/Pasted%20image%2020250418235552.png)

![](images/Pasted%20image%2020250418235606.png)

The php file was succesfully uploaded to the web site, now I'm gonna upload a reverse shell to gain access to the machine...

I got access to the machine uploading a php reverse shell as **www-data**, still haven't gotten the user flag:

![](images/Pasted%20image%2020250419001040.png)

I enumerated some ports in the intranet and I discovered the port 8000 is internally open and serves an http service, I'm gonna reverse port forward it using chisel...

A reverse port forwarding with chisel isn't available since I got this error and chatgpt says the following: 

![](images/Pasted%20image%2020250419002425.png)

==Uf, sí... ese error duele en los CTFs 😩==

==Tu binario de chisel fue compilado con una versión de glibc más nueva que la que tiene el sistema de la víctima.==

After enumerating the system for a while I discovered that I could access the **roy**'s home directory and not only that, there was a **project** directory inside that I could access too and there were some interesting files:

![](images/Pasted%20image%2020250419011659.png)

The "db.php" files indicates an attempt to connect to a DynamoDB database at **localhost:4566** :

![](images/Pasted%20image%2020250419011836.png)

So I tried to list the tables of this database using **aws** again but this time locally, and I had to reconfigure some test credentials just as I did before on my attacker end and then... I was ready to enumerate tables an their contents...

PD: Before doing my DB enumeration with **aws** I had to configure the Environment variable "HOME" like this since this is the variable taken when "aws configure" es executed...

![](images/Pasted%20image%2020250419012258.png)

![](images/Pasted%20image%2020250419012405.png)

![](images/Pasted%20image%2020250419012518.png)

I tried each password to pivot to user **roy** and the third one worked indeed, now I can get the user flag! gg

`roy : n2vM-<_K_Q:.Aa2`

Now I can reverse port forward via ssh the web service running at port 8000, and it resulted to be an unfinished webpage:

![](images/Pasted%20image%2020250419210827.png)

The index.php file of this unfinished site is in the directory **/var/www/bucket-app/index.php** which was accessible before... and there I could find some interesting php code:

![](images/Pasted%20image%2020250419211245.png)

The above code connects to filters the content based on its DynamoDB service and performs a scan of the alerts table. It then title . If there's a key that contains Ransomware title then it writes data value to a random html file inside files folder. Using the PD4ML utility it converts the HTML contents to a PDF file. By checking the list of tables, we observe that there's no table present in the DynamoDB database.

Let's configure the AWS credentials and create the table by issuing the following command:

 `aws --endpoint-url=http://localhost:4566 dynamodb create-table --table-name`  
`alerts  --attribute-definitions AttributeName=title,AttributeType=S`  
`AttributeName=data,AttributeType=S --key-schema`  
`AttributeName=title,KeyType=HASH AttributeName=data,KeyType=RANGE -`  
`provisioned-throughput ReadCapacityUnits=5,WriteCapacityUnits=5`

This creates a table called alerts with two attributes title and contents based on data . As application filters the Ransomware title, it is possible to insert a record with a sample HTML code. But the table is erased after a while so I have to operate fast!

`aws --endpoint-url=http://localhost:4566 dynamodb put-item --table-name alerts --item '{"title":{"S":"Ransomware"},"data":{"S":"<html><h1>test</h1></html>"}}'`

We send a POST request with action of get_alerts to trigger the HTML conversion.

![](images/Pasted%20image%2020250419211913.png)

Now I go to http://localhost:8000/files/result.pdf and I can see the test pdf file totally rendered by the html tags!

Checking the supported HTML tags for pd4ml reveals that we can also embed an external resource as PDF attachment using the attachment tag:

![](images/Pasted%20image%2020250419212117.png)

Let's verify this by attaching /etc/passwd file to the PDF:

![](images/Pasted%20image%2020250419212149.png)

The registry creation command is this one:

![](images/Pasted%20image%2020250419212952.png)

We can now send POST request to generate the new PDF. Let's save the PDF and click on the attachment.

I downloaded the attachment and I got the /etc/passwd file !!!

![](images/Pasted%20image%2020250419213122.png)

Now I want to see if I can download the **id_rsa** file inside the /root directory...

![](images/Pasted%20image%2020250419213338.png)

And I got it!  
Now I can connect as the root user...

![](images/Pasted%20image%2020250419213553.png)

And what's how I pwned Bucket! gg

<h1 style="background-color: green; text-align: center; color: white">TAGS</h1>

- Sistema: Linux
- Dificultad: Medium
- s3
- aws
- awscli
- LocalStack
- DynamoDB
- File upload
- Chisel
- ssh
- reverse port forwarding
- cloud hacking
- php debugging
- PD4ML
- LFI
- Local File Inclusion
