**Jenkins** is used as the CI build orchestrator.  There are 2 installations of jenkins.

### Artifactory @ UBQ

* Host: Artifactory `3.6.0 (rev. 30178)` is installed at http://172.16.0.80:8081/ that runs on port `8081`
* Artifactory Home:  `/var/opt/jfrog/artifactory/`
* Jenkins user: `artifactory`
* **Backup: Artifactory runs a daily and weekly backup of all its repositories and configuration.  The backup files are stored under `/var/opt/jfrog/artifactory/backups`.  The weekly backup files are retained for `1000 hours` while the daily backup files are overwritten at each run.

Important: `/var/opt/jfrog/artifactory/backups` need to be backed up to external device at least once a day**

### Jenkins @ Staging/Haryana

* Host: Jenkins is installed at http://10.188.8.16:8080/ that runs on port `8080`
* Jenkins Home:  `/var/lib/jenkins`
* Jenkins user: `jenkins`
* **Backup: The complete `/var/lib/jenkins` need to be backed up at least once a day**
* Login `buildadm` is used to connect to the Git repositories over `SSH`.
