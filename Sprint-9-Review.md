# Sprint #9 Review Notes

21st July 2020

## Sprint #9 Goal
ADES end-to-end stage-in/out and processing with authorised execution, with integration of Calrissian for job execution. Initial baseline version of PDP engine.

## User Management

* PEP resource registration and path-based resource mapping
* Initial PDP interactions
* Authorization design - see [Hector's PPT slides](EOEPCA_Release_0_2_Design_Choices.pdf)
* NOTE - Add open access case to release 0.2 use case

## Processing & Chaining

* Calrissian successfully integrated to replace Argo, with data stage-in
* JWT handling

## System Release Integration
* Outstanding problems resolved:
  * Creodias Load Balancer issues
  * Test suite execution issues
* 'Rancher Kubernetes Engine' (RKE) for Kubernetes cluster
  * Easier deployment to VMs
  * K8s Cluster can be instantiated (`rke up`) and destroyed (`rke remove`) easily
* ingress-controller deployed at cluster-level (rather than by user management)
* Release 0.1 tagged, deployed and successfully tested on CREODIAS
* Acceptance test executed externally (from dev platform) - all steps via public IP endpoint

## Release 0.2 Planning

Draft plan for Release 0.2 - https://docs.google.com/document/d/1Dzhf18yx-7L4NEX9Ya3xLqv6GZhcCVS4lPRdr6WkqGw/edit?usp=sharing

## Retrospective Outcomes

*See [PDF summary of Retrospective](Sprint-9-Retrospective.pdf)*

## Sprint #10 Goal

Establish the interfaces for the PDP and to design the PEP->ADES policy interface. Conclude the ADES deploy and stage-in/out mechanisms.
