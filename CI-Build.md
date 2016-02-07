## CI Build for Medics

* The CI builds for Medics is orchestrated through Jenkins.  It uses the CI Pipe (Upstream/Downstream) based method wherein each successful build will trigger another jenkins build as a downstream.

### @UBQ

The various build steps are:

* PharLite WAR: Built from git repository `git@gitlab:medics/medicslite-phar-proj.git`
* RegLite WAR : Built from git repository `git@gitlab:medics/medics-reg.git`
* Resources : Built from git repository `git@gitlab:medics/Haryana-dev-implProj.git`
* Core WAR : Built from git repository `git@gitlab:medics/Medics.git`
* Deploy to QA
* Functional Tests on QA
* Package Promote