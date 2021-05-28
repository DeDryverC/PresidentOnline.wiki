# Security aspects

## HTTPS

We are currently using Netlify to host our website

This hosting service uses "Let's Encrypt" to provide free HTTPS certificates for every domain used.

If you want, you can use your own domain name if you have one.

### Netlify also undergo every year a SOC 2 TYPE 2 test, and is conform to the GDPR rules

<img src="https://i.ibb.co/mbyfCJq/gdpr.png" alt="gdpr" border="0">

## Web security test 

We used the website "https://sitecheck.sucuri.net/" in order to test the security of our website

## Database security
### Fail2ban and UFW
We installed Fail2ban and Uncomplicated Firewall on the vps where the database stands to secure it from intrusions and put malicious ip's in jail for a certain time. Those framework and firewall will protect the data from our customers.
### Backup
A backup will be done every week using MySQL Workbench at first, and we will later set an automatic backup by using scripts
### Permissions
Our database is set with 2 users, the root user that will be the admin of our database and the player user, which has permissions only for actions that he could need for using our website.
