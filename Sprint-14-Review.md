# Sprint #14 Review Notes

29th Sept 2020

## Sprint #14 Goal

SYSTEM v0.2 integration and acceptance test. Agree release v0.3 scope and start development. Skeleton Resource Management components established in CI pipelines.

## System Integration

Issues remaining...

* User Management:
  * Re-producible acceptance test execution

* Processing:
  * Fix processing stage-out
  * Improve the 'kubeconfig' workaround
    * It is necessary to copy a kubeconfig file into the pod at runtime
    * The default behaviour should be to use the 'local' kubernetes within which the ADES is running (this is what the argo solution did). This is accessible from the ADES via http://localhost:8080/ to access the Kubernetes API (by virtual of 'kubeproxy' and default role having admin access)
    * See https://eoepca.atlassian.net/browse/EOEPCA-175
  * Refactor kubernetes-yaml as terraform-tf
  * Integrate various processing test scenarios to acceptance test

## Acceptance Test Data

Clarified approach to target the initial Resource Management components to support the test data + access required to support the acceptance test scenarios - in particular the processing cases that demonstrate different execution patterns (ref. https://eoepca.atlassian.net/browse/EOEPCA-157).

## Building Block Documentation

Discussion of the documentation required for BBs, including (for each): design, icd, user manual, qualification suite.<br>
Question: Can a BB wiki (GitHub) be regarded as a User Manual ?

**[ACTION Richard]** Review doc deliverables required of domain experts and advise domain teams accordingly.

## Release Schedule and v0.3 Planning
See https://docs.google.com/document/d/1x378-wmPuLPtqJadD2BqVY7USOQjkVohxgP6O5NITpU/edit?usp=sharing.

## Retrospective Outcomes

*See [PDF summary of Retrospective](Sprint-14-Retrospective.pdf)*

### Container Logging

Agreed that it needs to be improved.<br>
**[ACTION Richard]** To explore best practise for container logging in a Kubernetes environment. Start here https://docs.docker.com/config/containers/logging/.

## Sprint #15 Goal

Complete v0.2 acceptance. Extend user model and federation scenarios. Close the ADES + acceptance scenarios. Complete first building block integration + data sets.
