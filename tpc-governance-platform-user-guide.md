# Background
To build a sustainable ecosystem for third-party libraries of OpenHarmony applications, and continuously explore and incubate Third Party Component (TPC) projects and their teams with development potential, the OpenHarmony community builds an incubator and preferred platform for TPC projects, providing governance and engineering guidance and support for project development and community management. Currently, the platform prototype and some features are gradually open for use. This document is used to describe related operations. The figure below shows the overall framework.

<p align="center">
  <img src="./imgs/tpc-goverance-frawork_en.png" alt="Description" width="600"/>
</p>

<p align="center">Figure 1 TPC governance framework<p>

# TPC Governance Process and Rules
TPC project governance aims to help developers and users understand the current phase, expected development direction, and project maturity, promote community participation, improve transparency, and ensure project quality and ecosystem development through risk control. Based on the use scale of TPC in the HarmonyOS applications and the health of open source projects, TPC projects are classified into three levels by maturity: Sandbox, Incubating, and Graduated. TPC governance policies are designed for projects in different phases:
- **Sandbox project** is in the technical verification phase and has not been depended on by HarmonyOS applications. We encourage timely technical verification and developer contribution feedback to determine whether the project can be merged into the OpenHarmony TPC ecosystem.
- **Incubating project** has been used by some HarmonyOS applications and has a stable group of contributors. An incubating project can obtain market feedback and continuous contributions in a timely manner, increase the usage by HarmonyOS applications, expand the community scale, and improve project quality and stability.
- **Graduated project** has complete functions and stable performance. It is widely used by HarmonyOS applications and has a stable and large contributor group. Continuous governance of the graduated project can maintain its technological leadership, increase the number of users and contributors, ensure the project stability and sustainability, and promote the development of the entire TPC ecosystem.
## TPC Governance Process
TCP governance involves TPC SIG leaders, TPC Technical Advisory Group (TAG), TPC domain committers, and TPC project committers. Definitions and responsibilities vary based on the role.
- **TPC SIG leader**: TPC SIG governance team, which is responsible for reviewing the technical direction and maturity level of all TPC projects and supervising the project health.
- **TPC TAG**: a group of experts with specific TPC knowledge fields. It provides technical guidance and advice on specific items in TPC-SIG.
- **TPC domain committer**: committer of a technical domain, who has the permission to manage related technical projects.
- **TPC project committer**: project committer who has the permission to manage related projects.

With corresponding project management permissions, different roles are responsible for application, review, repository creation, and development in the project selection, sandbox, incubation, and graduation phases. The TPC governance platform provides workflow support for the preceding users and scenarios. **For details about TPC governance in the OpenHarmony community, see [OpenHarmony TPC Governance Charter](./tpc-governance-charter.md).**

## TPC Governance Indicator Dictionary
The purpose of TPC project governance is to ensure the legitimacy, compliance, and quality of TPC projects, reduce project risks, and improve the overall technology ecosystem. Check the license, compatibility, availability of dependent source code, community activeness, code quality, version lifecycle, and cyber security from five dimensions: **basic information**, **legal compliance**, **technology ecosystem**, **lifecycle**, and **cyber security** to ensure that software selection complies with legal requirements, avoid potential risks, improve system maintainability and security, establish a healthy software ecosystem, and promote project success and sustainable development. 
The TPC governance indicator dictionary contains items such as the indicator name, dimension, importance, risk clarification, indicator meaning, and scoring rules. Pay special attention to the ***risk clarification*** item, which indicates whether the applicant is required to clarify the risk item and confirm it with related owners (usually the TPC SIG leader and domain committer) if a risk alarm occurs on the corresponding indicator (reported by the TPC governance platform). If the value is **yes**, the project can enter the next phase only after all risks are clarified and confirmed. The ***meaning*** item contains two types of requirements, **rules** and **suggestions**, which are distinguished using square brackets. The **rules** item indicates the requirement that must be complied with, and the **suggestions** item indicates the best practice recommended to be complied with.

### Incubating Project
The following table lists the check items and scoring rules.
| **Dimension**| **Indicator**| **Importance**| **Risk Clarification**| **Meaning**| **Check/Scoring Rules**|
|------|------|------|------|------|------|
| Basic information| Adapted repository name| Low| N/A | The repository name must meet the community requirements for unified management.<br>[Rules]<br>1. Name the repository in the format of **ohos_*****softwareName***, where ***softwareName*** must be the same as the official name.<br>2. Do not use the sub-module name of the software as the software name.| Scoring is not required. Only check whether the requirements are met.|
| Basic information| Official website| Low| N/A | Official website of the introduced software.<br>[Rules]<br>1. Provide the official website of the software. If there is no official website, provide the project hosting address of the mainstream code hosting provider (such as GitHub and Gitee).| Scoring is not required. Only check whether the requirements are met.|
| Basic information| Source code address| Low| N/A | Official source code download address of the introduced software.<br>[Rules]<br>1. Provide the official download address of the software version source package for traceability.| Scoring is not required. Only check whether the requirements are met.|
| Cyber security| Binary artifact| High| Yes| Check whether the source code repository of the software contains binary artifacts.<br>[Suggestions]<br>Binary introduction is not recommended. Build the repository based on the source code. If necessary, the introduction must be decided by the TPC SIG, who can provide a building guide.| Set the score from 0 to 10, with **10** indicating the requirement is met and **0** indicating the requirement is not met.|
| Lifecycle| Software function normalization| High| Yes| Only one piece of software with the same function is introduced in OpenHarmony and TPC.<br>[Rules]<br>1. To avoid repeated introduction, only one piece of software with the same function among proactively selected open-source software and passively dependent open-source software is introduced to OpenHarmony and TPC.| Scoring is not required. Only check whether the requirements are met.|
| Legal compliance| License included| High| Yes| License compliance check of introduced software.<br>[Rules]<br>1. Do not use software that does not have a license or whose license is not an open source license approved by the Open Source Initiative (OSI).<br>[Suggestions]<br>1. Select the software whose project-level and file-level licenses and dependent software licenses are of the loose type.<br>2. All source code of the project contains the license header and copyright statement.| Set the score from 0 to 10. If the license is approved by OSI, **10** for a loose license, **8** for a weak loose license, and **6** for a non-loose license. If there is no project-level license or the license is not an open source license approved by OSI, the score is **0**.|
| Legal compliance| DCO | Medium| No| Check whether the originality statement is signed by the code submitter.<br>[Suggestions]<br>1. The project submitter should sign the DCO.| Set the score from 0 to 10. If all contributors sign the DCO, the score is **10**. If some contributors sign the DCO, the score is **8**. If no contributor signs the DCO, the score is **6**.|
| Legal compliance| License compatibility| High| Yes| Check the software license compatibility.<br>[Rules]<br>1. Do not introduce software and versions that have compatibility issues with project-level and file-level licenses.| Set the score from 0 to 10. If compatibility issues exist, the score is **0**. If there is no compatibility issue, the score is **10**.|
| Technology ecosystem| Dependency availability| High| Yes| Check the software dependency source code.<br>[Rules]<br>1. The libraries on which the project depends are open-source software and can be obtained publicly.| Set the score from 0 to 10. If the dependent library is open-source software, the score is **10**. Otherwise, the score is **0**.|
| Technology ecosystem| Code maintenance| High| No| Check community activeness and maintenance.<br>[Rules]<br>1. Use software in the maturity stage (indicating active code update and regular release) or growth stage (indicating active code update and frequent release). Do not use software in the decline stage (indicating no code update or new version release).| Set the score from 0 to 10. Calculate the average score using the OSS Compass activeness model in the last year, ranging from 0 to 10.|
| Technology ecosystem| Adaptation mode| High| Yes| OH TPC adaptation mode and introduction cost evaluation.<br>[Suggestions]<br>Preferentially introduce the TPC software through JS/TS adaptation or C/C++ library porting. It is not recommended that the TPC software be introduced through Java library overriding or the introduction is for reference only.| Set the score from 0 to 10. JS/TS adaptation: **10**; C/C++ library porting: **10**; for reference only: **8**; Java library overriding: **6**.|
| Technology ecosystem| Community support| High| No| Check community service and support.<br>[Suggestions]<br>1. It is not recommended to use the project if its community has no clear version plan, does not fix valid bugs, or does not pull requests for more than half a year.| Set the score from 0 to 10. Calculate the average score using the OSS Compass community service and support model in the last year, ranging from 0 to 10.|
| Lifecycle| Version lifecycle| High| Yes| Check whether the community maintenance lifecycle of the introduced software version ends.<br>[Suggestions]<br>1. Versions released within two years are preferred (calculated by the review date).<br>2. Versions that have reached End of Life (EOL) are not introduced.| Set the score from 0 to 10. **10** points if a version is released in the last two years; **6** points if a version has been released for more than two years; **4** points if no version is released; **0** point if a version has been archived in the repository.| 
| Cyber security| Security vulnerability| High| Yes| Check whether the introduced software and dependent source code have public vulnerabilities that are not fixed.<br>[Rules]<br>1. Do not use software (including passively dependent software) that reports positive virus alarms.<br>2. Do not use software with known vulnerabilities that are not fixed.| Set the score from 0 to 10. **10** points if no publicly unfixed vulnerability exists; **0** point if publicly unfixed vulnerabilities exist.|
| Cyber security| Vulnerability response mechanism| High| No| Check the vulnerability response mechanism of the introduced software.<br>[Rules]<br>1. The introduced open-source software must have a vulnerability feedback and fixing tracking management mechanism.| Set the score from 0 to 10. **10** points if the vulnerability response link (issue is used as the response mode by default) is available; **6** points if it is not available.|
| Technology ecosystem| Usage analysis| Medium| No| Usage analysis of the introduced software. Widely used software in the industry is preferred.<br>[Suggestions]<br>1. Mainstream suppliers/communities or community projects are preferred.<br>2. Software that is maturely used in the industry or has good performance is preferred.| Set the score from 0 to 10.<br>Scoring rules are to be determined.|
| Technology ecosystem| Software quality| Medium| No| Quality analysis of the introduced software, including code standards, cyclomatic complexity, code reuse, and test case coverage.<br>[Rules]<br>1. Do not introduce software that does not comply with the technical architecture and technology evolution.<br>[Suggestions]<br>1. Select more secure and flexible software that supports component-based and plugin-based technical architecture.<br>2. Select software with high code quality: few unsafe functions, standard code structure (low cyclomatic complexity), low repetition rate, code debugging function disabling, automatic build capability, and sufficient automatic tests.| Set the score from 0 to 10. <br>Final score = (Score of code repetition rate + Score of test coverage rate) / 2<br>Score of code repetition rate:<br>0% - 2% => 10<br>3% - 4% => 8<br>5% - 9% => 6<br>10% - 19% => 4<br>20% - 99% => 2<br>100% => 0<br>Score of test coverage rate:<br>80% - 100% => 10<br>70% - 79% => 8<br>50% - 69% => 6<br>30% - 49% => 4<br>1% - 29% => 2<br>0% => 0|
| Technology ecosystem| Patent risk| Medium| No| Risk analysis of introduced software patents.<br>[Suggestions]<br>1. Preferentially select software certified by the global patent protection community Open Invention Network (OIN). For software that has not been certified, patent risks need to be separately reviewed.| Set the score from 0 to 10.<br>Scoring rules are to be determined. |
|    |

### Graduated Project
The following table lists the check items and scoring rules.
| **Dimension**| **Indicator**| **Importance**| **Meaning**| **Check/Scoring Rules**|
|------|------|------|------|------|
| Legal compliance| License header and copyright statement| High| Check the license header and copyright statement of the source file of the incubating software. All source code of the project must contain the license header and copyright statement.| Set the score from 0 to 10, with **10** indicating the requirement is met and **0** indicating the requirement is not met.|
| Legal compliance| Snippet reference| High| A snippet of source code referenced should declare the original license and copyright statement, which cannot be changed. The license of the source code referenced must be compatible with that of the project.| 	Set the score from 0 to 10, with **10** indicating the requirement is met and **0** indicating the requirement is not met.|
| Legal compliance| DCO | Medium| Check whether the new code submitters all sign the DCO during incubation.	| Set the score from 0 to 10. **10** points if all contributors sign the DCO; **0** point otherwise.|
| Legal compliance| License included| High| Check whether the incubating software contains an OSI-approved open source license. The referenced or adapted open-source software must provide the **README.OpenSource** file in the root directory of the software repository and include the following information in the file: upstream software name, license, license file location, version, upstream community address of the corresponding version, software maintenance owner, and function description.| Set the score from 0 to 10, with **10** indicating the requirement is met and **0** indicating the requirement is not met.|
| Legal compliance| License compatibility| High| Check whether the upstream software license allows contributors to open source the derivative work code and which license is allowed.| Set the score from 0 to 10. If compatibility issues exist, the score is **0**. If there is no compatibility issue, the score is **10**.|
| Legal compliance| License and copyright statement anti-tampering| High| Check whether the license and copyright statement of third-party open-source software are tampered with. The license and copyright information of the original upstream software must be retained for works derived from the upstream software. The license and copyright statement of third-party open-source software cannot be tampered with in the project.| Set the score from 0 to 10, with **10** indicating the requirement is met and **0** indicating the requirement is not met.|
| Cyber security| Binary artifact| High| Check whether the source repository of the incubating software contains binary artifacts. Binary artifacts are not allowed because they will increase user risks.| Set the score from 0 to 10, with **10** indicating the requirement is met and **0** indicating the requirement is not met.|
| Cyber security| Security vulnerability| High| Check whether the incubating software and dependent source code have disclosed vulnerabilities that have not been fixed. Vulnerabilities of medium or higher severity that have been disclosed for more than 60 days and all critical vulnerabilities must be fixed.| Set the score from 0 to 10, with **10** indicating the requirement is met and **0** indicating the requirement is not met.|
| Cyber security| Software package signature| Medium| Check the data signature verification for software packages of incubating projects. Digital signatures must be provided for the released versions of projects to verify the integrity and reliability of downloaded packages.|	Set the score from 0 to 10. **10** points if digital verification is included; **6** points otherwise.|
| Technology ecosystem| README |	High| The repository must contain a README file in a specific location, and the names and content must comply with the standards (that is, brief description of project functions and incubation status).| Set the score from 0 to 10, with **10** indicating the requirement is met and **0** indicating the requirement is not met.|
| Technology ecosystem| Build document| High| The repository must provide build documents in a specific path or the README file.|	Set the score from 0 to 10, with **10** indicating the requirement is met and **0** indicating the requirement is not met.|
| Technology ecosystem| API reference| High| The repository shall provide API reference in specific path.| Set the score from 0 to 10, with **10** indicating the requirement is met and **0** indicating the requirement is not met.|
| Technology ecosystem| Committers file| Medium| Check the Committers file of the incubating project. Maintain a public list of committers with decision-making rights.| Set the score from 0 to 10, with **10** indicating the requirement is met and **0** indicating the requirement is not met.|
| Technology ecosystem| Issue management mechanism| Medium| Check the incubating software issue management and tracking system. The project must submit issues to track all problems, and classify and rate the registered issues.  | Set the score from 0 to 10. **10** points if the issues are classified and rated; **8** points if the registered issues are classified or rated; **6** points if the project submits issues to track all problems; **0** point if the requirements are not met.|
| Technology ecosystem| Issue response rate| Medium| Check the incubating software issue response. The project needs to respond to over 80% issues submitted in the past 2 to 12 months.| Set the score from 0 to 10. **6** points if the response rate in the past six months is less than 80%; **10** points otherwise.|
| Technology ecosystem| Issue response duration| Medium| Check the issue response duration of the incubating software. The initial response time of any vulnerability report of third-party software received in the past six months must be less than or equal to 14 days.| Set the score from 0 to 10. **10** points if the issue response duration is less than or equal to 14 days; **8** points if the duration lasts from 14 to 30 days; **0** point if there is no response; **6** points in other cases.|
| Technology ecosystem| Code review mechanism| Medium| Check the code review mechanism of incubating projects. Project code must be reviewed before being merged.|	Set the score from 0 to 10. **10** points if the review rate exceeds 80%; **6** points if the review rate ranges from 60% to 80%; **0** point for others.|
| Technology ecosystem| Buildability| High| Check whether the incubating project can build a working system. The project must support the building of a working system from the source code, and only open-source build tools can be used.| Set the score from 0 to 10, with **10** indicating the requirement is met and **0** indicating the requirement is not met.|
| Technology ecosystem| CI integration| High| CI integration check for incubating projects. The project should support the integration with the existing toolchain of the community and provide CI services.| Set the score from 0 to 10, with **10** indicating the requirement is met and **0** indicating the requirement is not met.|
| Technology ecosystem| Test coverage| High| Code quality check. Standard code structure (low cyclomatic complexity), low repetition rate, and fully automated tests are required while unsafe functions are not allowed.|	Set the score from 0 to 10. <br>Final score = (Score of code repetition rate + Score of test coverage rate) / 2<br>Score of code repetition rate:<br>0% - 2% => 10<br>3% - 4% => 8<br>5% - 9% => 6<br>10% - 19% => 4<br>20% - 99% => 2<br>100% => 0<br>Score of test coverage rate:<br>80% - 100% => 10<br>70% - 79% => 8<br>50% - 69% => 6<br>30% - 49% => 4<br>1% - 29% => 2<br>0% => 0
| Technology ecosystem| Incorporation with the upstream|	High| Adapted or new features of the incubating software are recommended to be incorporated into the upstream community. Before graduation, check whether the incorporation is implemented (such as submitting issues in the upstream community and pulling requests to discuss the requirements). Due to the service planning and open source policy of the upstream community, the feature code does not need to be incorporated into the upstream branch, however, related proposals and discussion records (issues and PRs) must be kept.| Set the score from 0 to 10. **10** points if the features are incorporated into the upstream branch; **6** points if incorporation issues and PRs are created in the upstream community; **0** point if the requirements are not met.|
| Lifecycle| Lifecycle statement| High| The released software must declare the lifecycle in the version release document or provide a unified lifecycle management policy for the community.| 	Set the score from 0 to 10, with **10** indicating the requirement is met and **0** indicating the requirement is not met.|
| Lifecycle| Release Notes | Medium| Release notes check for incubating projects. A released version must contain a clear release note in a specific position, describing version changes.| Set the score from 0 to 10, with **10** indicating the requirement is met and **0** indicating the requirement is not met.|
| |

# TPC Governance Platform
The platform prototype is built based on the open-source project [OSS Compass](https://compass.gitee.com/). OSS Compass is a public SaaS platform for health and ecosystem analysis of open-source communities. It collects a large amount of open-source project data from multiple platforms to help OpenHarmony-TPC governance complete tasks such as selection evaluation, development monitoring, and lifecycle maintenance.

TPC governance functions are provided as modules on the OSS-Compass SaaS platform for external systems. Currently, only invited developers and organizations can use the functions for trial. Users can log in to the platform and choose **OpenHarmony** on the navigation bar, or click [here](https://compass.gitee.com/oh) to access, as shown in Figure 2.

<p align="center">
  <img src="./imgs/oss-compass-navigation-bar_en.png" alt="Description" width="600"/>
</p>

<p align="center">Figure 2 Navigation bar on OSS-Compass</p>

If no **OpenHarmony** item is displayed in the navigation bar after login, the account is not in the initial open list or it is the first login. In this case, send your account information, including nickname and email address, (for details about how to obtain the account information, see [Viewing Account Information](#viewing-account-information)) and the application reason to yinyuancao@163.com or lishengbao147@gmail.com. We will handle the issue and provide feedback as soon as possible.

# How to Use
This section describes how to use the OSS Compass platform and the new **OpenHarmony** module. You can go to the corresponding topic as required.

## Platform Registration
You can visit the [OSS Compass homepage](https://compass.gitee.com/) and click **Sign In** (see Figure 3), or directly visit the [OSS Compass sign-in page](https://compass.gitee.com/auth/signin). Currently, you can only sign in to the platform using a GitHub or Gitee account for automatic registration (see Figure 4). If you do not have a platform account, register one on the corresponding platform.

<p align="center">
  <img src="./imgs/oss-compass-navigation-bar-all_en.png" alt="Description" width="600"/>
</p>

<p align="center">Figure 3 Navigation bar on OSS Compass (including the right side)</p>


<p align="center">
  <img src="./imgs/oss-compass-signin_en.png" alt="Description" width="300"/>
</p>

<p align="center">Figure 4 Sign-in page on OSS Compass</p>

After you click one of the sign-in buttons, the corresponding platform is displayed for authentication. After the authentication is successful, the OSS Compass user interface is automatically displayed. Figure 5 and Figure 6 show the authentication and sign-in pages of GitHub and Gitee. Note that if you choose to automatically create an OSS-Compass account through sign-in, you agree to the Terms of Use and Privacy Agreement of OSS Compass. You are advised to read the terms and agreement carefully before sign-in. During third-party sign-in authentication, only the basic account information is obtained. Related data will be used in strict accordance with the scenarios specified in the preceding documents and will not be used for other purposes.

<p align="center">
  <img src="./imgs/tpc-github-signin.png" alt="Description" width="300"/>
</p>

<p align="center">Figure 5 GitHub login/authentication</p>


<p align="center">
  <img src="./imgs/tpc-gitee-signin_en.png" alt="Description" width="600"/>
</p>

<p align="center">Figure 6 Gitee login/authentication</p>

## Viewing Account Information
You can view user information by choosing **Account Setting** on the drop-down menu under the user avatar after sign-in, or click [User Profile](https://compass.gitee.com/settings/profile) to directly access, as shown in Figure 7.

<p align="center">
  <img src="./imgs/oss-compass-profile_en.png" alt="Description" width="600"/>
</p>

<p align="center">Figure 7 Account setting on OSS Compass</p>

## Sandbox Project (Incubation Preparation)
## Incubating Project
### Applying for an Incubating Project Report
Before turning a project to an incubating project on OpenHarmony-TPC, you need to apply for a project report by clicking **TPC Governance** > **Incubating Project** > **Report Application**, as shown in Figure 8.

<p align="center">
  <img src="./imgs/incubation-report-application_en.png" alt="Description" width="600"/>
</p>

<p align="center">Figure 8 Report application</p>

The fields marked with an asterisk (*) are mandatory. The table below describes the fields. 
| **Field**| **Description**| **Mandatory**|  
|-------|-------| ------ |
| Software name| Project name of the report.| Yes|
| Domain| Domain classified based on the software type. The options include UI, database, and network protocol.| Yes|
| Developer| Software vendor or author information. The code hosting platform ID is provided for individual projects.| Yes|
| Official website| Official website of the software. If there is no official website, enter the source code address.| Yes|
| Programming language| Major software programming language (with the highest percentage of code lines)| Yes|
| Source code address| Software source code address. The addresses of mainstream code hosting platforms such as GitHub and Gitee are preferred.| Yes|
| Introduction mode| Software introduction modes are provided, such as Java library adaptation, JS/TS adaptation, or C/C++ library porting and reference.| Yes|
| Vulnerability response mechanism| Links are provided for vulnerability feedback and response services.| Yes|

After filling in related fields, click **Submit** to redirect to the **Application List** page.

### Viewing the Incubating Project Report
After the report is submitted, you can view the application report and historical report status on the **Application List** page in **TPC Governance** > **Incubating Project** (as shown in Figure 9). **Generating** indicates that the project is being analyzed, and **Finished** indicates that the report has been generated. You can click the report to view the details, as shown in Figure 10.

<p align="center">
  <img src="./imgs/incubation-report-list_en.png" alt="Description" width="600"/>
</p>

<p align="center">Figure 9 Report list</p>

<p align="center">
  <img src="./imgs/incubation-report-details_en.png" alt="Description" width="600"/>
</p>

<p align="center">Figure 10 Report details</p>

**NOTE**<br>You can click the modification icon in the upper right corner of the basic information area on the report details page to modify the information. Currently, only the software name, domain, and developer can be modified, and the one who modifies the information (usually the report submitter) must have the report management permission. If you cannot find the modification icon in the area, you do not have the permission to modify the report. In this case, contact the report submitter.

### Applying for an Incubating Project
After the report is generated, you can apply for an incubating project by clicking **TPC Governance** > **Incubating Project** > **Report Application**, as shown in Figure 11.

<p align="center">
  <img src="./imgs/incubation-project-application_en.png" alt="Description" width="600"/>
</p>

<p align="center">Figure 11 Application page</p>

Select a software report on the **Selection Application** page.

<p align="center">
  <img src="./imgs/incubation-project-application-report-choose_en.png" alt="Description" width="600"/>
</p>

<p align="center">Figure 12 Selection page</p>

After the report is selected and submitted, information such as the incubation period, requirement source, and adapted repository is mandatory.

<p align="center">
  <img src="./imgs/incubation-project-application-info_en.png" alt="Description" width="600"/>
</p>

<p align="center">Figure 13 Information filling</p>

After you fill in related information and submit the application, the Gitee repository **OpenHarmony-TPC/docs** is displayed for you to create an issue, whose content is automatically generated based on the information. After checking that the information is correct, you can create the issue.

<p align="center">
  <img src="./imgs/incubation-issue-create_en.png" alt="Description" width="600"/>
</p>

<p align="center">Figure 14 Issue creation</p>

After the issue is created, TPC SIG leaders and domain committers will receive an email notification.
