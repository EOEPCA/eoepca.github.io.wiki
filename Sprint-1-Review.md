
# Sprint #1 Review Notes

## Demonstration

Some actions resulting from demonstration discussions...

- **[ACTION/SystemTeam]** Consider possibility to sponsor Gluu project

- **[ACTION/SystemTeam]** Ensure there is not a build-up of old transient build images on Dockerhub<br>
_Wasn't discussed but occured to me during the demo_

- **[ACTION/Richard]** Chase vouchers from ESA for use on DIAS

## Retrospective Outcomes

*See also [PDF summary of Retrospective](Sprint-1-Retrospective.pdf)*

- **How to handle 'ad-hoc' authoring of documentation**<br>
General concensus around the following principles:
  - ideally documentation associated to features should be part of the story that implements the feature (ref. Definition of Done)
  - for specific documentation needs then use dedicated targetted 'documentation' Jira tasks/stories
  - create a 'General Documentation' EPIC to act as a parent to organise all such documentation-specific stories
  <br>

  **[ACTION/SystemTeam]** - Create EPIC for 'Documentation'

- **Remembering to use _Smart Commits_**<br>
Recognising the value in Smart Commits (e.g. to trace/understand the work done for a story), and also the fact that its easy to forget - then we all resolve to 'try harder' to remember. Additionally, Hector mentioned that git hooks can be used, but with the concern that it may be too invasive for developers.<br>
**[ACTION/Hector]** - Share an example of such a git hook<br>
**[ACTION/SystemTeam]** - Consider whether use of git hooks is useful

- **Lack of managed Kubernetes infrastructure**<br>
Recognition that k8s is complex to setup (and use), but currently the DIAS do not provide this managed solution.<br>
Cesare mention a CREODIAS recipe that may be useful - links:
  - https://creodias.eu/knowledgebase
  - https://creodias.eu/knowledgebase?p_p_auth=DbxHb5dA&p_p_id=101&p_p_lifecycle=0&p_p_state=maximized&p_p_mode=view&_101_struts_action=%2Fasset_publisher%2Fview_content&_101_returnToFullPageURL=https%3A%2F%2Fcreodias.eu%2Fknowledgebase%3Fp_auth%3DRmx4QavO%26p_p_id%3D3%26p_p_lifecycle%3D1%26p_p_state%3Dnormal%26p_p_state_rcv%3D1&_101_assetEntryId=130631&_101_type=content&_101_urlTitle=how-to-configure-kubernetes&redirect=https%3A%2F%2Fcreodias.eu%2Fknowledgebase%3Fp_p_id%3D3%26p_p_lifecycle%3D0%26p_p_state%3Dmaximized%26p_p_mode%3Dview%26_3_modifieddayTo%3D30%26_3_cur%3D1%26_3_modifiedyearTo%3D2018%26_3_entryClassName%3D%26_3_keywords%3Dkubernetes%26_3_formDate%3D1585649099880%26_3_modifieddayFrom%3D29%26_3_format%3D%26_3_modifiedyearFrom%3D2018%26_3_modifiedfrom%3D06%252F29%252F2018%26_3_documentsSearchContainerPrimaryKeys%3D19_PORTLET_114545%252C19_PORTLET_133483%252C19_PORTLET_90856%252C19_PORTLET_90393%252C19_PORTLET_61884%252C19_PORTLET_61935%252C19_PORTLET_61905%252C19_PORTLET_90849%252C19_PORTLET_122786%252C19_PORTLET_122720%252C19_PORTLET_122752%252C19_PORTLET_122737%252C19_PORTLET_121652%252C19_PORTLET_121617%252C19_PORTLET_89791%252C15_PORTLET_45425%252C15_PORTLET_88201%252C15_PORTLET_32775%252C15_PORTLET_32779%252C15_PORTLET_32787%252C15_PORTLET_89089%252C15_PORTLET_89147%252C15_PORTLET_42895%252C15_PORTLET_47104%252C15_PORTLET_42967%252C15_PORTLET_42995%252C15_PORTLET_45421%252C15_PORTLET_47013%252C15_PORTLET_47132%252C15_PORTLET_47029%252C15_PORTLET_46592%252C15_PORTLET_47041%252C15_PORTLET_47124%252C15_PORTLET_47128%252C15_PORTLET_47112%252C15_PORTLET_53164%252C15_PORTLET_52894%252C15_PORTLET_53140%252C15_PORTLET_53152%252C15_PORTLET_55796%252C15_PORTLET_76708%252C15_PORTLET_77639%252C15_PORTLET_68577%252C15_PORTLET_81071%252C15_PORTLET_85855%252C15_PORTLET_85911%252C15_PORTLET_85959%252C15_PORTLET_86269%252C15_PORTLET_86301%252C15_PORTLET_86385%26_3_assetCategoryIds%3D%26_3_modifiedselection%3D0%26_3_assetTagNames%3D%26_3_modified%3D%26_3_modifiedmonthTo%3D5%26_3_modifiedmonthFrom%3D5%26_3_modifiedto%3D06%252F30%252F2018%26_3_struts_action%3D%252Fsearch%252Fsearch&inheritRedirect=true
  <br>

  **[ACTION/Jose]** - Investigate CREODIAS recipe

- **Many github repositories**<br>
With many repositores it becomes more difficult to understand the purpose of each and the role played in the wider system.<br>
**[ACTION/Richard]** - Attempt to summarise each repository and map their relationships.
