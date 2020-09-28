# Sprint #14 Review Notes

29th Sept 2020

## Sprint #13 Goal

* SYSTEM v0.2 integration and acceptance test
* Agree release v0.3 scope and start development
* Skeleton Resource Management components established in CI pipelines

## System Integration

Issues remaining...

* User Management:
  * Re-producible acceptance test execution

* Processing:
  * Fix processing stage-out
  * Improve the 'kubeconfig' workaround
    * It is necessary to copy a kubeconfig file into the pod at runtime
    * The default behaviour should be to use the 'local' kubernetes within which the ADES is running (this is what the argo solution did). This is accessible from the ADES via http://localhost:8080/ to access the Kubernetes API (by virtual of 'kubeproxy' and default role having admin access)
  * Refactor kubernetes-yaml as terraform-tf
  * Integrate various processing test scenarios to acceptance test


## Release Schedule and v0.3 Planning
See https://docs.google.com/document/d/1x378-wmPuLPtqJadD2BqVY7USOQjkVohxgP6O5NITpU/edit?usp=sharing.

## Retrospective Outcomes

*See [PDF summary of Retrospective](Sprint-13-Retrospective.pdf)*

## Sprint #15 Goal

* Resolve system integration issues, complete acceptance tests with Processing E2E scenarios/patterns (ref. EOEPCA-157)
* UM: tbd, PC: tbd, RM: tbd
