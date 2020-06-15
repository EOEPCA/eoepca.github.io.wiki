
# Sprint #3 Review Notes

28th April 2020

## Sprint #3 Goal

User to authenticate and administer their profile, with session management. Deploy/undeploy applications to the ADES and the ability to submit and monitor the workflow to Argo.

## Achievements

* User to authenticate and administer their profile, with session management.
* Deploy/undeploy applications to the ADES
* Ability to submit and monitor the workflow to Argo

## Retrospective Outcomes

*See also [PDF summary of Retrospective](Sprint-3-Retrospective.pdf)*

Summary of main discussion points...

* **Pre-release** - During early May we can start to integrate the existing components into the deployment on CREODIAS.

* **Sprint Demonstration** - Sprint planning should reserve a short amount of time to prepare the demo - but highly polished demos are not required - implementation achievements should be favoured

* **Story Specifications** - Relevant standards/specifications should be agreed upfront

* **CREODIAS Budget** - System Team to make interim arrangements to continue the CREODIAS funding until the ESA vouchers arrive

## NOTES

### User Management

* Propogate logout to all devices ?

### System

* TF state file is exposed to public - this should be remedied
  * Ref. [EOEPCA-93](https://eoepca.atlassian.net/browse/EOEPCA-93)

### First Release - Minimum Viable Product

* Does not need a nice web interface
* Simple functional demonstration through, e.g. curl/postman commands etc., is sufficient
* System Team to define a use case that captures the target MVP for the first release. This use case can form the basis of the release acceptance test
