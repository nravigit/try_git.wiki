Synchronisation of Git repositories between UBQ and Haryana DC

Sync host: `10.188.8.14`
Sync user id: `buildadm`
Sync_HOME: `/home/buildadm/remote`, `/home/buildadm/local`

Clone: UBQ Git -> /home/buildadm/remote/<reponame>
Local repository: /home/buildadm/local/<reponame>.git

### Steps to create synchronisation for a new repository ###

A clone of Medics git repository is set up at Haryana DC `10.188.8.14:/home/buildadm/remote`

a. Create a local repository

* login to `10.188.8.14` as `buildadm`
* `cd /home/buildadm/local`
* `git init --bare Medics.git`

b. Create a clone repo
* `cd /home/buildadm/remote`  
* `git clone git@172.16.0.82:medics/Medics.git`
* `cd Medics`

c. Connect Remote and Local
* `git remote add local buildadm@10.188.8.14:/home/buildadm/local/Medics.git`
* `cd /home/buildadm/remote`

d. Add the new repository to `/home/buildadm/remote/repo-list`

* E.g. if the clone path for a repo is `/home/buildadm/remote/Medics` then the `repo-list` should be added with `Medics`

e. Synchronise
* `./sync`
* The new repository will be synced from UBQ every 10 minutes

### The following repositories have already been configured for synchronisation

* Medics
* medicslist-phar-proj
* medics-reg

### How to clone to a new workspace

* Clone to the synchronised repositories 
* SSH RSA Keys based connection

--Steps--

* Create SSH RSA keys on your client machine
* "Append" the SSH public keys to 10.188.8.14:/home/buildadm/.ssh/authorized_keys
* `git clone buildadm@10.188.8.14:/home/buildadm/local/<repo>.git`  (repos are listed in point #3 above)
* You could also use your IDE (Eclipse, NetBeans...) and clone
* Please note that the `local` repository should be used for `READ_ONLY` purposes.  A push back to the local repository will be rendered unusable and the process of setting up the `sync` needs to be done all over.
