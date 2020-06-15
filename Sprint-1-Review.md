
# Sprint #1 Review Notes

31st March 2020

## Sprint #1 Goal

Establish development environments and skeleton building block pipelines.

## Achievements

* Setup of tooling for CI/CD pipelines
* Establish initial User Management building blocks
* Establish initial Processing & Chaining building blocks

## Demonstration

Some actions resulting from demonstration discussions...

- **[ACTION/SystemTeam]** Consider possibility to sponsor Gluu project

- **[~~ACTION/SystemTeam~~]** Ensure there is not a build-up of old transient build images on Dockerhub<br>
_Wasn't discussed but occured to me during the demo_<br>
=> DONE - created Jira task EOEPCA-81

- **[ACTION/Richard]** Chase vouchers from ESA for use on DIAS

## Retrospective Outcomes

*See also [PDF summary of Retrospective](Sprint-1-Retrospective.pdf)*

- **How to handle 'ad-hoc' authoring of documentation**<br>
General concensus around the following principles:
  - ideally documentation associated to features should be part of the story that implements the feature (ref. Definition of Done)
  - for specific documentation needs then use dedicated targetted 'documentation' Jira tasks/stories
  - create a 'General Documentation' Epic to act as a parent to organise all such documentation-specific stories
  <br>

  **[~~ACTION/SystemTeam~~]** - Create Epic for 'Documentation'<br>
  => DONE - created Jira Epic EOEPCA-80

- **Remembering to use _Smart Commits_**<br>
Recognising the value in Smart Commits (e.g. to trace/understand the work done for a story), and also the fact that its easy to forget - then we all resolve to 'try harder' to remember. Additionally, Hector mentioned that git hooks can be used, but with the concern that it may be too invasive for developers.<br>
**[ACTION/Hector]** - Share an example of such a git hook<br>
**[ACTION/SystemTeam]** - Consider whether use of git hooks is useful

- **Lack of managed Kubernetes infrastructure**<br>
Recognition that k8s is complex to setup (and use), but currently the DIAS do not provide this managed solution.<br>
Cesare mentioned a CREODIAS recipe that may be useful - links:
  - https://creodias.eu/knowledgebase
  - https://creodias.eu/faq-other/-/asset_publisher/SIs09LQL6Gct/content/how-to-configure-kubernetes
  <br>

  **[ACTION/Jose]** - Investigate CREODIAS recipe

- **Many github repositories**<br>
With many repositores it becomes more difficult to understand the purpose of each and the role played in the wider system.<br>
**[ACTION/Richard]** - Attempt to summarise each repository and map their relationships.
