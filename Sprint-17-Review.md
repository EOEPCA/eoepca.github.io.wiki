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

## System Integration

Workarounds for remaining problems:
* 'user_name' field in JWTs<br>
  *Workaround is to edit the client's OpenID configuration in Gluu*
* System components requiring 'open' SCIM access<br>
  *Workaround is to manual edit the SCIM policy in Gluu after installation*

## Release Schedule and v0.3 Planning
See https://docs.google.com/document/d/1x378-wmPuLPtqJadD2BqVY7USOQjkVohxgP6O5NITpU/edit?usp=sharing.

## Retrospective Outcomes

*See [PDF summary of Retrospective](Sprint-17-Retrospective.pdf)*

## Sprint #18 Goal

Acceptance test and publish v0.2.

