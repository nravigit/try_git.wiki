## CI Build for Medics

* The CI builds for Medics is orchestrated through Jenkins.  It uses the CI Pipe (Upstream/Downstream) based method wherein each successful build will trigger another jenkins build as a downstream.

### @UBQ

The various build steps are:  (The job links are snapshots; new jobs could replace based on the git branch)

* [PharLite WAR](http://172.16.0.81:8080/job/medics_CI_custom_pharlite_war/): Built from git repository `git@gitlab:medics/medicslite-phar-proj.git`
* [RegLite WAR](http://172.16.0.81:8080/job/medics_CI_custom_reglite_war/) : Built from git repository `git@gitlab:medics/medics-reg.git`
* [Resources](http://172.16.0.81:8080/job/medics_CI_custom_resources/) : Built from git repository `git@gitlab:medics/Haryana-dev-implProj.git`
* [Core WAR](http://172.16.0.81:8080/job/medics_CI_custom_Automation_War/) : Built from git repository `git@gitlab:medics/Medics.git`
* [Deploy](http://172.16.0.81:8080/job/medics_CI_custom_deploy_matrix/) to QA
* [Functional Tests](http://172.16.0.81:8080/job/medics_CI_custom_fuctional_test/) on QA
* Package Promote [Phar](http://172.16.0.81:8080/job/medics_CI_4_1_202_Automation_Promote_Phar/), [Reg](http://172.16.0.81:8080/job/medics_CI_4_1_202_Automation_Promote_Reg/) and [Core](http://172.16.0.81:8080/job/medics_CI_4_1_202_Automation_Promote_Core/)


### Building Medics @UBQ

* Each of the Medics build stages are parameterised that pass pre-defined parameters to the build and further pass them to the downstream jobs.
* The build jobs are chained to be run as a downstream of the pervious build job.
* The builds are run the order -> Pharlite war->Regulate war->Resources->Core war.
* Further on, the deploy jobs are run with the Matrix configuration that can run simultaneous deployment.
* Build Parameter `ARTIFACT_VERSION` is key to the build that decides on the version to be built and deployed.
* All of the build is controlled by the make file `Medics/Makefile`.
* The helper scripts called by the `Makefile` are stored under `Medics/antbuild/ci_scripts`.

#### Makefile targets

| Target | Scope | Function | 
|-------|:-------:|-------| 
|switch_promote|Staging|Switch jenkins workspace to the promoted tag for Core|
|switch_promote_reg|Staging|Switch jenkins workspace to the promoted tag for Reglite|
|switch_promote_phar|Staging|Switch jenkins workspace to the promoted tag for Pharlite|
|local_package_build|Dev + Staging|Main target to build Core War|
|war_build|Dev + Staging|Sub target to build Core War|
|copy_war|Dev + Staging|Copy Resources and Sql to Dist folder|
|artifactory_deploy|Dev + Staging|Deploy Core war to Artifactory|
|hmis_pharlite|Dev + Staging|Main target to build Pharlite war|
|hmis_reglite|Dev + Staging|Main target to build Reglite war|
|hmis_pharlite_war|Dev + Staging|Sub target to build Pharlite war|
|hmis_pharlite_artifactory_deploy|Dev + Staging|Sub target to deploy Pharlite war to Artifactory|
|hmis_pharlite_tag|Dev + Staging|Sub target to tag Pharlite war build|
|hmis_reglite_war|Dev + Staging|Sub target to build Reglite war|
|hmis_reglite_artifactory_deploy|Dev + Staging|Sub target to deploy Reglite war to Artifactory|
|hmis_reglite_tag|Dev + Staging|Sub target to tag Reglite war|
|fetch_war|Dev + Staging|Main target to download war files from Artifactory|
|fetch_war_core|Dev + Staging|Sub target to download Core war file from Artifactory|
|fetch_war_resources|Dev + Staging|Sub target to download Resources tar file from Artifactory|
|fetch_war_phar|Dev + Staging|Sub target to download Pharlite war file from Artifactory|
|fetch_war_reg||Dev + Staging|Sub target to download Reglite war file from Artifactory|
|apply_context|Dev + Staging|Main target to apply env. specifics to war files before deploy|
|apply_context_phar|Dev + Staging|Apply env. specifics to Pharlite war file before deploy|
|apply_context_reg|Dev + Staging|Apply env. specifics to Reglite war file before deploy|
|apply_context_core|Dev + Staging|Apply env. specifics to Core war file before deploy|
|deploy|Dev + Staging|Main target to deploy|
|deploy_core|Dev + Staging|Sub target to deploy Core|
|deploy_reg|Dev + Staging|Sub target to deploy Reglite|
|deploy_phar|Dev + Staging|Sub target to deploy Pharlite|
|deploy_db|Dev + Staging|Deploy/Run db scripts|
|fetch_tar|Dev + Staging|Download db scripts from Artifactory for deployment|
|db_scripts|Dev + Staging|Extract db scripts from tar ball|
|deploy_appln|Dev + Staging|Main target to deploy War files|
|deploy_appln_core|Dev + Staging|Sub target to deploy Core war|
|deploy_appln_phar|Dev + Staging|Sub target to deploy Pharlite war|
|deploy_appln_reg|Dev + Staging|Sub target to deploy Regulate war|
|resources|Dev + Staging|Extract resources tar ball|
|exec_db_scripts|Dev + Staging|Execute db scripts|

#### Build Parameters


|Parameter|Scope|Purpose|
|---------|---------|----------|
|deploy_env|Dev + Staging|Identifies the environment to be deployed in, typical QA, Stage1, Prod2...|
|ARTIFACTORY_VERSION|Dev + Staging|Identifies/Passes versions of War/packages to be built/deployed
|WAR_FILE|Dev + Staging|Same as ARTIFACTORY_VERSION|
|FOLDERNAME|Dev + Staging|Passes resources information to Core war build|
|BRANCH|Dev + Staging|Identifies the git branch to be used in build|
|ARTIFACT_VERSION_IMPL|Dev + Staging|Passes resources information to Core war build|
|WORKSPACE_IMPL|Dev + Staging|Passes resources information to Core war build|
|FOLDERNAME_IMPL|Dev + Staging|Passes resources information to Core war build|
