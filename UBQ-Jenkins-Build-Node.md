## Jenkins build node (slave)

* Builder(`172.16.0.80`) is the Jenkins build node (slave) for UBQ
* The builder has an maximum executor limit set to `3`
* This means, at any point in time, we can have `3` jenkins builds running on the builder concurrently
* The builder node is added to label `BUILDERS`
* More nodes can be added to Jenkins and also added to label `BUILDERS` to add capacity to jenkins
* The builder host `172.16.0.80` connects to jenkins master over ssh.
* `buildadm` is the user used to connect the build node (slave)