* Builder(`172.16.0.80`) is the Jenkins build node for UBQ.
* The builder has an maximum executor limit set to `3`.
* This means, at any point in time, we can have 3 jenkins builds running on the builder concurrently.