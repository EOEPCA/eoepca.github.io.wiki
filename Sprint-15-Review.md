# Sprint #15 Review Notes

13th Oct 2020

## Sprint #15 Goal

Complete v0.2 acceptance. Extend user model and federation scenarios. Close the ADES + acceptance scenarios. Complete first building block integration + data sets.

## Resource Management

Good progress with helm and deployment of services to local minikube.
Initial access to CREODIAS for data preparation.

## Processing & Chaining

ADES v0.2 is now ready and will be tagged.
Demonstration of process execution.

## User Management

Planned stories completed.
Demonstration of API keys and RPT validation logic.

## System Integration

Successful repeated execution of the release/v0.2 branch…
* reset minikube
* deploy EOEPCA
* manual Gluu edits (as above)
* execute acceptance tests - SUCCESS
* execute acceptance tests again - SUCCESS

ADES integration…
* proc-ades running locally in minikube with execution of ‘vegetation-index’ app
* results pushed to nextcloud

What remains…
* Integrate v0.2 proc-ades with PEP
* Update system acceptance tests for v0.2 ADES - ideally integrate Fabrice’s various apps for different patterns
* Integrate proc-ades deployment into automation (terraform)


## Release Schedule and v0.3 Planning
See https://docs.google.com/document/d/1x378-wmPuLPtqJadD2BqVY7USOQjkVohxgP6O5NITpU/edit?usp=sharing.

## Retrospective Outcomes

*See [PDF summary of Retrospective](Sprint-15-Retrospective.pdf)*

## Sprint #16 Goal

SYS: Integrate proc-ades into v0.2 automated deployment and acceptance test
RM: Catalogue and Data Access components ready for system integration with sample Sentinel 2A data (Greece 1 month)
UM: Federation scenarios and authorisation policies
P&C: Integrate CWL wrapper and bootstrap resource registration
