# Running ATC checks & AUnit tests on a static ABAP Environment system

[back to main](https://github.com/SAP-samples/abap-platform-ci-cd-samples/tree/main)

## Description

This pipeline goes through the following steps:

* Pulling the specified software components / Git repositories
* Running default ABAP Test Cockpit (ATC) checks based on the repositories defined in the repositories.yml file
* Running default AUnit tests based on the repositories defined in the repositories.yml file

For this a static, preconfigured system is being used.

Prerequisites are:

* Communication Arrangement SAP_COM_0948 was [created via Service Key](https://help.sap.com/viewer/65de2977205c403bbc107264b8eccf4b/Cloud/en-US/1cc5a1da02594b93a70f6c0fe2bfdfe8.html) with the default Service Key name: `sap_com_0948`
* Communication Arrangement SAP_COM_0901 was [created via Service Key](https://help.sap.com/viewer/65de2977205c403bbc107264b8eccf4b/Cloud/en-US/1cc5a1da02594b93a70f6c0fe2bfdfe8.html) with the default Service Key name: `sap_com_0901`
* Communication Arrangement SAP_COM_0735 was [created via Service Key](https://help.sap.com/viewer/65de2977205c403bbc107264b8eccf4b/Cloud/en-US/1cc5a1da02594b93a70f6c0fe2bfdfe8.html) with the default Service Key name: `sap_com_0735`
* Initial [clone of software components](https://help.sap.com/viewer/65de2977205c403bbc107264b8eccf4b/Cloud/en-US/18564c54f529496ba420d4c83545a2ce.html) was triggered via the Manage Software Components app

Recommendation:

* [ABAP  System](https://help.sap.com/viewer/65de2977205c403bbc107264b8eccf4b/Cloud/en-US/f0163565eb554f009f990652ca41d1c6.html) was created via Cloud Cockpit with provisioning Parameter `is_development_allowed = false` 

Credentials and hostname of the ABAP system are retrieved from the service key configured in .pipeline/config.yml

The ATC results are displayed using the [Warnings Next Generation Plugin](https://www.jenkins.io/doc/pipeline/steps/warnings-ng/#warnings-next-generation-plugin). If you don't want to use this plugin - or if it's not available on your Jenkins server - leave out the extension for the ATC stage (.pipeline/extensions/ATC.groovy).

## Local smoke run
If you want to run something locally without SAP BTP credentials, you can run a minimal "smoke" pipeline:

1. Start Jenkins locally (Homebrew):
   - `brew services start jenkins-lts`
   - Open `http://localhost:8080`
   - Use the initial admin password from `~/.jenkins/secrets/initialAdminPassword`
2. Create a Pipeline job pointing to this repo.
3. Add an environment variable `LOCAL_RUN=true` in the job configuration.
4. Run the job. It will print the local files and exit.

When you're ready to run the real ABAP pipeline, remove `LOCAL_RUN` and configure the shared library `piper-lib-os` plus the SAP BTP credentials described in the prerequisites above.
