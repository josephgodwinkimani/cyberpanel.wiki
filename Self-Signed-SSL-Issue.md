Go to **OLS WebAdmin Console** of your server i.e `https://SERVER_URL:7080` use admin and password you chose for CyberPanel admin panel

If you cannot log in. Using SSH Terminal run `adminPass` add new password

![ols](https://community.cyberpanel.net/uploads/default/original/2X/5/526e49f3ab288bfb2eff397d2a60464c51f5b628.png)

## Delete all keys and certificates for respective website

Then you delete all private keys and certificates for respective website from server:

```bash
$ rm -f /etc/letsencrypt/live/mydomain.com/privkey.pem && rm -f /etc/letsencrypt/live/mydomain.com/fullchain.pem
```

## Issue SSL Certificate

Then run this command from [How to fix SSL issues in CyberPanel](https://community.cyberpanel.net/t/how-to-fix-ssl-issues-in-cyberpanel/90#debugging-with-command-line-6)

```bash
$ /root/.acme.sh/acme.sh --upgrade --auto-upgrade

$ /root/.acme.sh/acme.sh --issue -d mydomain.com -d www.mydomain.com --cert-file /etc/letsencrypt/live/mydomain.com/cert.pem --key-file /etc/letsencrypt/live/mydomain.com/privkey.pem --fullchain-file /etc/letsencrypt/live/mydomain.com/fullchain.pem -w /usr/local/lsws/Example/html --force --debug

## Add paths to the Private Keys and `fullchain.pem`

**fullchain.pem:** This is the file contains both your ssl certificate and intermediate certificates.

```
Go back to OLS and add the privatekey `/etc/letsencrypt/live/mydomain.com/privkey.pem` and fullchain `/etc/letsencrypt/live/mydomain.com/fullchain.pem` links to the vHost of the domain

![ols](https://community.cyberpanel.net/uploads/default/original/2X/5/526e49f3ab288bfb2eff397d2a60464c51f5b628.png)