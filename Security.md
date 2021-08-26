# Security aspects

## HTTPS

Because we are using a vps that has no DNS, we have no domain name and we can't setup a TLS certificate with certbot, but as soon as we would have it we would have set it up with those few commands:
```
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d notresite.com -d www.notresite.com
```

And we can see how much time we have left with:
```
sudo systemctl status certbot.timer
```

## Website & Database security
### Fail2ban and UFW
We installed Fail2ban and Uncomplicated Firewall on the vps where the database and the website are standing to secure it from intrusions and put malicious ip's in jail for a certain time. Those framework and firewall will protect the data from our customers.
### Backup
For the website we have github that keeps all the website versions and for the database a backup will be done every week using MySQL Workbench at first, and we will later set an automatic backup by using scripts.
### Permissions
Our database is set with 2 users, the root user that will be the admin of our database and the player user, which has permissions only for actions that he could need for using our website.

## Software security
We used the last versions of ReactJS and Node.js to be sure that we have the last security patches on our application