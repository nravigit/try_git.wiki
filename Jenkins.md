**Jenkins** is used as the CI build orchestrator.  There are 2 installations of jenkins.

### Jenkins @ UBQ

* Host: Jenkins version `1.601` is installed at http://172.16.0.81:8080/ that runs on port `8080`
* Jenkins Home:  `/var/lib/jenkins`
* Jenkins user: `jenkins`
* **Backup: The complete `/var/lib/jenkins` need to be backed up at least once a day**
* Build Nodes: See [here](http://172.16.0.82/medics/Medics/wikis/UBQ_Jenkins_Build_Node)
* Login `buildadm` is used to connect to the Git repositories over `SSH`.

### Jenkins @ Staging/Haryana

* Host: Jenkins is installed at http://10.188.8.16:8080/ that runs on port `8080`
* Jenkins Home:  `/var/lib/jenkins`
* Jenkins user: `jenkins`
* **Backup: The complete `/var/lib/jenkins` need to be backed up at least once a day**
* Login `buildadm` is used to connect to the Git repositories over `SSH`.

### Jenkins Plugins

* The list of jenkins `plugins` can be found at `/var/lib/jenkins/plugins`



