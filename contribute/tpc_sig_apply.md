# Applying for OpenHarmony-TPC Repository Creation

### Overview

OpenHarmony-TPC integrates open-source third-party libraries on OpenHarmony to help you quickly develop OpenHarmony applications. The repository creation includes the following steps:

1. TPC_SIG pre-review.
2. Architecture SIG review.
3. Filling in the SIG repository creation e-flow

### TPC_SIG Pre-Review

[TPC_SIG](https://gitcode.com/openharmony/community/blob/master/sig/sig_tpc/sig_tpc.md) is responsible for the governance of the OpenHamrony-TPC community. The repository creation of the `OpenHarmony` third-party library needs to undergo `TPC_SIG` pre-review before architecture SIG review.

To help developers and users understand the current phase, expected development direction, and maturity of the project, promote community participation, improve transparency, and ensure project quality and ecosystem development through risk control, the OpenHarmony-TPC community builds the incubator and preferred platform for the TPC project, that is [OSS Compass](https://compass.gitee.com/). For details about how to register, log in to, and use this platform, see [TPC Governance Platform](../tpc-governance-platform-user-guide.md#tpc-governance-platform).

You need to apply for an incubation report and an incubating project on [OSS Compass](https://compass.gitee.com/), and send the reports for TPC_SIG pre-review. The main steps are as follows:

**1.** [Apply for an incubation report](../tpc-governance-platform-user-guide.md#apply-for-an-incubation-report).

**2.** [Apply for an incubating project](../tpc-governance-platform-user-guide.md#apply-for-an-incubating-project).

**3.** Clarify risk items.

When applying for an incubating project, you need to clarify the risk items in the incubation report. Otherwise, the application cannot pass the TPC_SIG review. The details are as follows.

&nbsp;![Risk item](../imgs/risk_display.png)

&nbsp;![Risk clarification](../imgs/risk_explain.png)

After all risk items are clarified, wait for the review by the owner of each domain (including the TPC_SIG leader, domain committer, compliance expert, and legal expert). After the report passes, you can submit the online report to the TPC_SIG meeting for pre-review.

**4.** Apply for TPC_SIG meeting.

- Application address: [OpenHarmony-TPC Meeting Topic Application](https://docs.qq.com/sheet/DQUFYQmtCRU13aXpw?tab=z6d3qj)
- Materials: application report of the incubating project
- Meeting time: 9-12 a.m. every Thursday

### Architecture SIG Review

1. Topic submission
- Submission address: [Architecture SIG review submission](https://shimo.im/sheets/StzhuFkEk38enrnl/MODOC)
  
  If the application party is involved in the meeting, it is recommended that the topic participants notify the application party of the meeting.

- Meeting time: 9-12 a.m. every Tuesday

  Topics must be submitted before the end of work on last Sunday, and the materials must be sent to the topic collector (yangna3@huawei.com).

2. Material preparation

- For details, see [Template](https://gitcode.com/openharmony/community/blob/master/sig/sig_architecture/meetings/repository_review_template.pptx).
- The materials must focus on the scenarios, values, and corresponding capabilities of the third-party library.
- If the component involves whether it can be incorporated into the upstream community, the communication record with the upstream community is required.
- The selection part is mainly based on the incubation report of the TPC Governance Platform.
- TPC_SIG meeting pre-review minutes (subject to the email minutes)

### Filling in the SIG Repository Creation E-Flow

After the e-flow is approved by the architecture SIG, you can log in to the OpenHarmony Digital Collaboration Platform for repository creation.

1. Log in to the [OpenHarmony Digital Collaboration Platform](http://ci.openharmony.cn/workbench/cicd/codecontrol/list).<br>
   &nbsp;![Login](../imgs/ci_login1.png)
   &nbsp;![Login](../imgs/ci_login2_en.png)

2. Create a SIG on the **SIG Repository** page.<br>
    The following figure shows the procedure.<br>
    &nbsp;![Repository creation procedure](../imgs/warehouse_create_step_en.png)
3. Filling in the SIG repository application.<br>
    &nbsp;![Content filling](../imgs/warehouse_infomations.png)<br>
    ***After the application is approved by the architecture SIG, the meeting minutes are uploaded to https://lists.openatom.io/hyperkitty/list/dev@openharmony.io/. You can search for the meeting minutes by time on this website.***
4. Submit the application. You can contact the approver in the `Approver` column. After the application is approved, the repository is automatically created.
