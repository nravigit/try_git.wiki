# GitLab

GitLab is the source management tool for Medics.  The flavour used is a community edition with version `GitLab 7.9.0 16d6f0e`.  Visit http://gitlab/help for documentation on Administration of GitLab including Backup and User Management.

* Login: `buildadm` is the administrator and build management account used to manage GitLab
* Host: GitLab is hosted on `172.16.0.82`.  The home of GitLab installation is under `/var/opt/gitlab`
* Repositories: Medics GitLab repositories are under `/var/opt/gitlab/git-data` owned by user `git`
* Backup: GitLab runs a backup daily configured as a cron job

     `00 1 * * * gitlab-rake gitlab:backup:create && /bin/cp /home/backups/``ls -r /home/backups |head -1`` /backupmount/.`

Apart from git-data, the `/etc/gitlab` is also backed up by calling `172.16.0.82:/etc_git_backup.sh`

     `00 00 * * * /etc_git_backup.sh`

Note: /backupmount is a filesystem mounted from Ubq_Fileserver as below:

     `172.16.0.70:/mnt/Ubq_FileServer_HDD/ci_backup/builder_backup on /backupmount type nfs (rw,vers=4,addr=172.16.0.70,clientaddr=172.16.0.82)`
***

**Backup of GitLab** `repositories` **and** `/etc` **is of utmost importance and need to be performed at least once a day**
***
## GitLab control
Run any of the GitLab control commands as `root` and only `root`

##### Start
GitLab can be started using the commandset `gitlab-ctl start`

##### Stop
`gitlab-ctl stop`

##### Restart
`gitlab-ctl restart`

##### Status
`gitlab-ctl status`

##### More
Just type `gitlab-ctl`

