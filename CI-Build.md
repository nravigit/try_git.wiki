## CI Build for Medics

* The CI builds for Medics is orchestrated through Jenkins.  It uses the CI Pipe (Upstream/Downstream) based method wherein each successful build will trigger another jenkins build as a downstream.

### @UBQ

The various build steps are:

* PharLite WAR
* RegLite WAR
* Resources
* Core WAR
* Deploy to QA
* Functional Tests on QA
* Package Promote