Open ports: 22,80

![](images/Pasted%20image%2020241221182008.png)

- The running app in port 80 seems to be  a monitoring application named **secureSEC**

![](images/Pasted%20image%2020241221182408.png)

- Neither dirsearch or wfuzz found anything useful
- The source code of the page doesn't have redirections or hidden data
- There are potential users at some of the notifications in the web page (Carlota and Juan)

I tried to brute force ssh with hydra on both user carlota and juan and I had good luck with carlota ! 

![](images/Pasted%20image%2020241221184759.png)

`carlota : babygirl`

<h1 style="background-color: blue; text-align: center; color: white">PRIVILEGE ESCALATION</h1>

Once inside I noticed there are 3 other users besides carlota:

![](images/Pasted%20image%2020241221185540.png)

Maybe I'll have to pivot to other user 

Having a look to carlota's Desktop I found an image.jpg file inside the ~/Desktop/fotos/vacaciones/ directory and I downloaded it to my machine.

I looked for a secret inside the image with stegseek (but I also could've used steghide since there wasn't any passphrase):

![](images/Pasted%20image%2020241221191104.png)

![](images/Pasted%20image%2020241221191117.png)

And the dumped secret results in a base64 text, which I suppose is a password, let's decode it...

And indeed it's a password:

? : eslacasadepinypon

I'm trying to pivot to another user with this password using hydra again...

And  found a match with user **oscar**

`oscar: eslacasadepinypon`

![](images/Pasted%20image%2020241221191503.png)

Now I'm going to login as user **oscar** to see if there's something useful...

The first thing I tried was **sudo -l** and I noticed user oscar may run ruby as root with no password, so I looked for a payload in GTFObins and It worked at the first try to escalate to root !

![](images/Pasted%20image%2020241221191818.png)

And that's how I pwned **Amor** GG

<h1 style="background-color: green; text-align: center; color: white">TAGS</h1>

- Sistema: Linux
- Dificultad: Easy
- Hydra
- steghide
- stegseek
- ruby
