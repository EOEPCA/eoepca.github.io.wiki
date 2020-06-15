
# Sprint #5 Review Notes

26th May 2020

## Sprint #5 Goal

To implement all features identified for Release 0.1 and to perform a pre-release system integration.

## Achievements

* Established PDP with baseline policies
* User profile on-boarding flow
* ADES input stage-in
* Execution of CWL to Kubernetes via Argo

## Retrospective Outcomes

*See also [PDF summary of Retrospective](Sprint-5-Retrospective.pdf)*

## Summary of main discussion points...

### Achievements

Recognition of the milestone achievements:
* First Epic completed - User Login
* ADES with deploy/undeploy that exposes WPS 1.0/2.0 and OGC API Processes (with transactional extension)
...round of applause

### Master System ICD

Questions:
* Who is in charge?
* What's the approach for authoring?
* What should its content be?

Discussion...
* The document authoring will be led by the System Team with support from the Domain Teams
* Agreement that use cases are a good approach to identify/introduce the interfaces, and so make the document more useful
* The MSICD should work with building blocks and no deeper - and should link out to BB docs to provide detail - rather than duplicate

First use case...
* Hector to elaborate a sequence diagram for the user access flow for a user requesting a processing operation at the ADES
  * Should consider the interface flows between Login Service, PEP/PDP, ADES etc.
* **This will also help to better understand the useage of the PEP with _Building Blocks_ using UMA**

### Too Long Meetings

It was recognised that some meetings were taking a long time...

* **General**
  * Deep technical discussions should be avoided (they rarely involve everyone) and should be deferred for discussion outside the meeting

* **Sprint Review Meeting**
  * Should focus demonstrations on those that are most interesting to share progress knowledge - without the need for deep technical detail unless of gernal benefit
  * Possibility to organise demo agenda so that individuals can time their attendance - but this defeats the objective to have a single team with knowledge sharing

* **Daily System Meeting**<br>
  The following was agreed:
  * Avoid long technical discussions that should be deferred
  * Have the meeting later in the day to avoid disrupting morning concentration
  * Every day is too often - switch to every other day<br>

  **Thus, the new meeting schedule is 12pm CEST Mon, Weds, Fri.**

## Sprint #6 Goal

To finalise and publish Release 0.1 by configuring all BB artefacts/documents, and integrating/testing on the cloud 'staging' environment.
