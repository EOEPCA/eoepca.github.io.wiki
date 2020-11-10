# Sprint #17 Review Notes

10th Nov 2020

## Sprint #17 Goal

Complete integration of ADES with PEP for dynamic resources. Prepare for integration of RM components with ADES for data stage-in/out.

## User Management

TBD

## Resource Management

TBD

## Processing & Chaining

TBD

## SYSTEM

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

Acceptance test and publish v0.2.
Progress integration of ADES with Resource Management Catalogue and Data Access.
Simplify deployment and configuration of User Management components.

