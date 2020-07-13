# Sprint #8 Review Notes

7th July 2020

## Sprint #8 Goal

To finalise and publish Release 0.1. Propagation of the authenticated user’s context into the ADES.

## System Release Integration

### Achievements
* Automated creation of infrastructure (VMs/networks) on Creodias (Terraform) -> Issue #1
* Automated creation of platform infrastructure on Creodias:
  * Kubernetes cluster
  * Shared persistence via dedicated NFS server
* Automated deployment of EOEPCA system onto Kubernetes
  * Solved building block dependency startup issues
  * Simplified use of persistent volumes
* Execution of automated acceptance test suite with some issues (running locally not on Creodias) -> Issues #2 and #3

### Remaining integration issues
1. Load balancer not working correctly on Creodias - this prevents successful deployment and execution of test suite
1. Failure of LoginServiceInteraction test
   1. Known problem with solution
1. Test suite works best on first run, subsequent runs encounter errors
   1.Known problem with solution

## Processing (ADES) doc updates

* Master system ICD
  * Need to elaborate flow of authorisation context through all interactions, e.g. stage-in/out
  * See pull request
* ADES design
  * Good doc structure - align other BBs to this

## Release 0.2 use case

Should include flow of authorisation context through all interactions, e.g. ADES stage-in/out, and catalogue.
Explore where to configure authorisation PDP vs BB (ADES)

## Retrospective Outcomes

*See [PDF summary of Retrospective](Sprint-8-Retrospective.pdf)*

## Sprint #9 Goal

ADES end-to-end stage-in/out and processing with authorised execution, with integration of Calrissian for job execution. Initial baseline version of PDP engine.
