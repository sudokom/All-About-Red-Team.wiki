# [1] Response Manipulation leads to Account Takeover
### Description
This finding mainly relies on misusage of OTP to check user’s authentication which they bypass its OTP check using response manipulation.

### Login Process of the App
This program’s user authentication is a bit different from other. It doesn’t take any password at login page. Instead, it would send an OTP to your e-mail everytime you login, and you need to provide the correct OTP within a few minutes in order to gain a successful login. A successful login request and response is as per below:
![](https://miro.medium.com/max/1400/1*XqWwu9xpfBa4kF3GQrL87w.png)

So, a POST request was made together with the OTP and e-mail address. If it is correct, it would returns a verified status, userid and a token. After the front-end has received this message, front-end would make another request together with the token to access user’s information:
![](https://miro.medium.com/max/1400/1*dqtIYvbxSbY6aAEuprOb6A.png)

However, if the OTP is incorrect, it would return something like below:
![](https://miro.medium.com/max/1400/1*S_5wNipX9maR43at-Slryg.png)

After logging in for several times, I noticed something wrong here. I noticed that for each time I login, the token does not change at all and this token has been used kind of as a session cookies to determine user’s authentication. So, I try to use response manipulation to login to the web app with a wrong OTP.

### How to Reproduce the Bug
The bug can be reproduced by following few steps:

1. Copy the successful login response message below:
![](https://miro.medium.com/max/828/1*QxpAXFvIMV7EL0F0Oxj-xw.png)

2. Now, turn on Burp and set intercept as On.
3. Follow normal login procedure. After an OTP is sent to your e-mail, forget about it. Input 0000 as the OTP and intercept the request. Then, press Action -> Do Intercetp -> Response to this request:
![](https://miro.medium.com/max/828/1*I08vPushZKT0TExKGyihDg.png)

4. Now, forward the request, you should receive the login failed message:
![](https://miro.medium.com/max/828/1*S_5wNipX9maR43at-Slryg.png)

5. Now, paste the response you copied in step 1 and press forward. Then, you would successully bypass the OTP check and lead you to your login session.


***

### Refferences
* https://medium.com/techiepedia/response-manipulation-leads-to-account-takeover-e1a250acb003
* https://systemweakness.com/response-manipulation-in-the-admin-panel-lead-to-pii-leakage-2926b89ea2d0
* https://infosecwriteups.com/how-response-manipulation-got-me-a-little-but-sweet-bounty-38b515ca0910