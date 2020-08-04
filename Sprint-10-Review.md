# Sprint #10 Review Notes

4th Aug 2020

## Sprint #10 Goal
Establish the interfaces for the PDP and to design the PEP->ADES policy interface. Conclude the ADES deploy and stage-in/out mechanisms.

## User Management
* Updates to Master System design doc + PDP design doc
  * Policy
  * Interfaces to other (non-UM) components
* PDP XACML endpoint
* Policy API endpoint

## Processing & Chaining
* Deploy app using catalogue entry
* Run CWL workflow with Calrissian
* Stage out the results to Nextcloud and update the Resource Catalogue
* Use of Postman for pre-canned requests
  * Create an organisation for EOEPCA - invite members

## System Integration
* System READMEs updated for:
  * Top-level Overview - with pathways for Cloud (CREODIAS) and Local-dev (minimkube) deployments
  * Create infrastructure on CREODIAS
  * Create Kubernetes cluster with Rancher Kubernetes Engine (RKE)
  * Create Kubernetes cluster with minikube
  * Deploy EOEPCA to k8s
  * Run acceptance tests
* Updated v0.1 Release Note page, with reference to the above

## Release 0.2 Planning
Re-planning in progress - Original release 0.2 plan deferred due to need for design discussions/decisions regarding component access to authorization policy - impacted by holidays.
https://drive.google.com/drive/folders/1rmXam214ahzWaxN_0S7h1hFnnq-NsFxp?usp=sharing

## Retrospective Outcomes

*See [PDF summary of Retrospective](Sprint-10-Retrospective.pdf)*

## Sprint #11 Goal

Refine the ADES implementation. Target authorization scenarios for release 0.2.

