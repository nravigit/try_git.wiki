Synchronisation of Git repositories between UBQ and Haryana DC

Sync host: `10.188.8.14`
Sync user id: `buildadm`
Sync_HOME: `/home/buildadm/remote`, `/home/buildadm/local`

Clone: UBQ Git -> /home/buildadm/remote/<reponame>
Local repository: /home/buildadm/local/<reponame>.git

Steps to create synchronisation

1. A clone of Medics git repository is set up at Haryana DC `10.188.8.14:/home/buildadm/remote`

* login to `10.188.8.14` as `buildadm`
* `cd /home/buildadm/local`
* `git init --bare Medics.git`
* `cd /home/buildadm/remote`  
* `git clone git@172.16.0.82:medics/Medics.git`
* `cd Medics`
* `git remote add local buildadm@10.188.8.14:/home/buildadm/local/Medics.git`
* `cd /home/buildadm/remote`
* `./sync`
