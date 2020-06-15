
# Sprint #6 Review Notes

9th June 2020

## Sprint #6 Goal

To finalise and publish Release 0.1 by configuring all BB artefacts/documents, and integrating/testing on the cloud 'staging' environment.

## Achievements

* ADES results stage-out
* Staging environment established on CREODIAS
* Building block documentation updates in preparation for release 0.1

## Work Outstanding for Release 0.1
* staging environment
  * single node -> multi node
    * add on installation setup
    * persistent volumes for multi node (use of cinder)
  * network policies
    * permission problems remain
    * oxauth cannot configure with certificates - request to nginx is blocked
* consider local devs using more representative local k8s setup
* PEP proxy not accepting chunks - support streamed responses

* Logging from components can be improved - need system level approach
  * What is the industry best practice ?

* Resolve problems with staging environment on CREODIAS
* ADES execute not working in deployed configuration (ref. argo integration)
  * use of kubectl proxy to access Kubernetes API from within the ADES pod
    * need credentials for this access
    * can use a dedicated container in the pod to run the kubectl proxy
  * use DNS in argo.json
    * maybe pass as variables from the terraform scripts
  * use of PVC for argo (cinder dynamic provisioning)
* Update the acceptance tests robot scripts for end-to-end tests
  * plus include some error cases as required
* Formalise the release - tag BBs, perform clean acceptance run etc. (see not-done stories)

* Workspace (Resource Management) - mock with Nextcloud providing WebDAV endpoint for output files

## Retrospective Outcomes

*See also [PDF summary of Retrospective](Sprint-6-Retrospective.pdf)*

## Summary of main discussion points...

TBD

## Sprint #7 Goal

Same as Sprint #6...

To finalise and publish Release 0.1 by configuring all BB artefacts/documents, and integrating/testing on the cloud 'staging' environment.
