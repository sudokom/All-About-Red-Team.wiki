## Get Reflected XSS within 3 minutes
### STEP 1 — Subdomain Enumeration
![](https://miro.medium.com/max/828/1*j2SaDoJijvKYhFYHUq9oMQ.png)

Descend as deep as you can. Now you can use any tool for enumeration such as [assetfinder](https://github.com/tomnomnom/assetfinder), [sublist3r](https://github.com/aboul3la/Sublist3r), [subfinder ](https://github.com/projectdiscovery/subfinder)etc. I use assetfinder with httprobe...

`assetfinder -subs-only | httprobe`

![](https://miro.medium.com/max/750/1*yp4LlLSmEEPpfpKdLGv7mQ.png)

Here is our target : [client-beta.global.chalet.8x8.com](https://client-beta.global.chalet.8x8.com/)

### STEP — 2 Directory discovery
![](https://miro.medium.com/max/1400/1*EA7xYXWPsDWO6Jw4xWjHBg.png)

You can use [filebuster](https://github.com/henshin/filebuster), [dirsearch ](https://github.com/maurosoria/dirsearch)or [gobuster ](https://github.com/OJ/gobuster). I use dirsearch...

`dirsearch.py -u “[client-beta.global.chalet.8x8.com](https://client-beta.global.chalet.8x8.com/)” -e html,json`

### STEP — 3 Hidden parameters are gold
![](https://miro.medium.com/max/750/1*_q0WXicjF0bKi2pLrIPmqw.png)

bad_params!! Let’s use arjun to find hidden parameters.

![](https://miro.medium.com/max/828/1*0K5Gfq2I-wbNYHJap1x4lw.png)

Now we have a get parameter on the blank page. 👌 Let’s try to get XSS !!

`Payload : “><img onerror=alert(1) src>`

![](https://miro.medium.com/max/1400/1*aO0WD1_-7Q--uHFbMv8PfQ.png)

### Refferences:
* https://medium.com/@gguzelkokar.mdbf15/get-reflected-xss-within-3-minutes-baa314e25489
* https://github.com/sudokom/NewbieBounty/wiki/XSS-Injections
