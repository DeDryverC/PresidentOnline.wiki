# Security aspects

## HTTPS

We are currently using Firebase to host our website

This hosting service provides free HTTPS certificates for every domain used.

If you want, you can use your own domain name if you have one.

### Firebase also protect data for the GDPR
![](http://image.noelshack.com/fichiers/2021/21/5/1622228668-image-2021-05-28-210423.png)
## Web security test 

We used the website "https://sitecheck.sucuri.net/" in order to test the security of our website
and it shows up that despite the fact that we have no firewall, the website is safe

## Database security
### Fail2ban and UFW
We installed Fail2ban and Uncomplicated Firewall on the vps where the database stands to secure it from intrusions and put malicious ip's in jail for a certain time. Those framework and firewall will protect the data from our customers.
### Backup
A backup will be done every week using MySQL Workbench at first, and we will later set an automatic backup by using scripts
### Permissions
Our database is set with 2 users, the root user that will be the admin of our database and the player user, which has permissions only for actions that he could need for using our website.

## Software security
We used the last versions of ReactJS and Node.js to be sure that we have the last security patches on our application