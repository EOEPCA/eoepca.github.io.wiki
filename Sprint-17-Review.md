# Sprint #17 Review Notes

10th Nov 2020

## Sprint #17 Goal

Complete integration of ADES with PEP for dynamic resources. Prepare for integration of RM components with ADES for data stage-in/out.

## User Management

The following stories were demonstrated and closed:
* EOEPCA-165 ~ [USP] T&C Review Section
* EOEPCA-178 ~ [PEP] Default protection of resources
* EOEPCA-179 ~ [User Management] Creation of Wikis and ICDs for Building Blocks
* EOEPCA-187 ~ [PEP] Allow both RPT and ID Token Forwarding
* EOEPCA-194 ~ [PEP] Usage of relative URLs without proxy prefix

## Resource Management

The following stories were demonstrated and closed:
* EOEPCA-170 ~ [RM-DAS] Initial setup of Data Access Services & Data Ingestion building blocks

## Processing & Chaining

The following stories were demonstrated and closed:
* EOEPCA-180 ~ [ADES] Namespace and volumes per job
* EOEPCA-181 ~ [ADES] Cleaning after job execution + options for workspace save
* EOEPCA-193 ~ [PDE] Create docker with the Processor Development Environment

## SYSTEM

The following stories were demonstrated and closed:
* EOEPCA-167 ~ System v0.2 ADES integration

### Developer support system

* shared dev deployment on CREODIAS [richard]
  * dedicated login service deployment on CREODIAS
* run PEP locally for BB development
  * extra developer tricks/procedures for working with PEP

### Design

Specific design dicsussions:
* **Resource Ownership** - https://docs.google.com/document/d/1kffKiyR_WRlc_5gHA2B3_xHKP06UMSskz-DLA1pkmkc/edit#
* **ADES -> Workspace Stage-out Interface** - https://docs.google.com/document/d/15EsLcGscDbvSPu1_QHy9DB3nSmFKf4YZxMFtHNsEQNE/edit?usp=sharing

### Integration

Workarounds for remaining problems:
* 'user_name' field in JWTs<br>
  *Workaround is to edit the client's OpenID configuration in Gluu*
* System components requiring 'open' SCIM access<br>
  *Workaround is to manual edit the SCIM policy in Gluu after installation*

### Alternatives to Travis-CI

Travis-CI has been taken over and its free offering is diminished...
* Consider whether BBs should be able to use what they want, as long as they include in GitHub their build script/config. E.g. if using Jenkins then to share their job config file
* For 'eoepca' system repository consider migrating to GitHub Actions

## Release Schedule and v0.3 Planning
See https://docs.google.com/document/d/1x378-wmPuLPtqJadD2BqVY7USOQjkVohxgP6O5NITpU/edit?usp=sharing.

## Retrospective Outcomes

*See [PDF summary of Retrospective](Sprint-17-Retrospective.pdf)*

## Sprint #18 Goal

* Acceptance test and publish v0.2
* Progress integration of ADES with Resource Management Catalogue and Data Access
* Simplify deployment and configuration of User Management components, and ensure adequate supporting documentation
