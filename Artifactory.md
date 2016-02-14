**Artifactory** is used as the central binary repository build orchestrator.  There are 2 installations of Artifactory.

### Artifactory @ UBQ

* Host: Artifactory `3.6.0 (rev. 30178)` is installed at http://172.16.0.80:8081/ that runs on port `8081`
* Artifactory Home:  `/var/opt/jfrog/artifactory/`
* Jenkins user: `artifactory`
* Backup: Artifactory runs a daily (Sunday to Friday @ 2AM) and weekly (Saturday @ 2AM) backup of all its repositories and configuration.  The backup files are stored under `/var/opt/jfrog/artifactory/backups`.  The weekly backup files are retained for `1000 hours` while the daily backup files are overwritten at each run.

**Important: `/var/opt/jfrog/artifactory/backups` need to be backed up to external device at least once a day**

### Artifactory @ Haryana

* Host: Artifactory `3.6.0 (rev. 30178)` is installed at http://10.188.8.14:8081/ that runs on port `8081`
* Artifactory Home:  `/var/opt/jfrog/artifactory/`
* Jenkins user: `artifactory`
* Backup: Artifactory runs a daily (Sunday to Friday @ 2AM) and weekly (Saturday @ 2AM) backup of all its repositories and configuration.  The backup files are stored under `/var/opt/jfrog/artifactory/backups`.  The weekly backup files are retained for `1000 hours` while the daily backup files are overwritten at each run.

**Important: `/var/opt/jfrog/artifactory/backups` need to be backed up to external device at least once a day**


### Usage

* Artifactory is used a dual purpose.
* Stores all binaries: War files, tar files.
* Also stores environment specific configuration file: `env.config` identified by the environment.
* `env.config` is used to repack war files based on the environment to be deployed.  This is achieved by passing build parameter `deploy_env`.