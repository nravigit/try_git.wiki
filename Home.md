
GitLab is the source management tool for Medics.  The flavour used is a community edition with version `GitLab 7.9.0 16d6f0e`.  Visit http://gitlab/help for documentation on GitLab and its uses.

Login: `buildadm` is the administrator and build management account used to manage GitLab.

* Host: GitLab is hosted on `172.16.0.82`.  The home of GitLab installation is under `/var/opt/gitlab`.
* Repositories: Medics GitLab repositories are under `/var/opt/gitlab/git-data` owned by user `git`.
* Backup: GitLab runs a backup daily configured as a cron job.
`00 1 * * * gitlab-rake gitlab:backup:create && /bin/cp /home/backups/``ls -r /home/backups |head -1`` /backupmount/.`
Apart from git-data, the `/etc/gitlab` is also backed up by calling 172.16.0.82:/etc_git_backup.sh
