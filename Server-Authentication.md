**Using `cap clone` Command**

The production server will need to pass a public key to the staging server in order to use the cap clone command. Even with general file transfer commands like rsync or scp, an authentication will need to be setup between the servers. If not setup, you may see errors or restricted access when trying to send files between servers. 

The cap clone command with basically syncs the staging server to be in match/mirror the assets on the production server ( WordPress assets like images, database, and anything in the uploads folder).  

This should already be setup with existing chapman servers.

Otherwise **follow these steps** to configure authentication between servers:

* ssh into production server: `ssh [user]@production-server.com`

* While logged into production, `ssh [user]@staging-server.com`

* Continue with yes, if this prompt pops up :

```
The authenticity of host '198.51.100.0 (198.51.100.0)' can't be established.
RSA key fingerprint is b1:2d:33:67:ce:35:4d:5f:f3:a8:cd:c0:c4:48:86:12.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added '198.51.100.0' (RSA) to the list of known hosts.
user@198.51.100.0's password: 
```
* Ensure production server has a public key that is located on the staging server.  
If not create one under the server user that owns the wordpress install:

Log into production server as user & [Generate](https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys--2) public key: `ssh-keygen -t rsa`

_This will create public/private keys under user that deploys/owns the wordpress directories._

* On production: `ssh-copy-id [user]@staging-server.com`

Or manually copy public key (id_rsa.pub) and log into staging server

Add this public key to

`/home/[user]/.ssh/authorized_keys`

***

Production server should now be able to **send and transfer files** to the staging server.


