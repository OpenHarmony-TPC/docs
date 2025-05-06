# OpenHarmony-TPC 建仓申请介绍

### 简介

OpenHamrony-TPC用于汇集OpenHarmony系统上的开源三方库，帮助应用开发者快速开发OpenHarmony应用。OpenHarmony-TPC共建仓库的创建流程主要包含以下几个步骤：

1. TPC_SIG预审。
2. 架构SIG评审。
3. sig建仓电子填写。

### TPC_SIG预审

[TPC_SIG](https://gitee.com/openharmony/community/blob/master/sig/sig_tpc/sig_tpc_cn.md) 主要负责OpenHamrony-TPC社区治理工作，`OpenHarmony`三方库建仓需要由`TPC_SIG`进行预审且通过后才能去架构sig进行建仓评审。

为了帮助开发者和用户了解项目当前所处阶段、预期的发展方向和成熟度，促进社区参与，提高透明度，通过风险控制保障项目质量和生态发展，OpenHarmony-TPC社区打造TPC项目的孵化器和优选平台(简称[TPC治理平台](https://compass.gitee.com/), TPC治理平台的注册登录以及使用可参考文档[TPC治理平台介绍](https://gitcode.com/openharmony-tpc/docs/blob/master/tpc-governance-platform-user-guide.md#tpc%E6%B2%BB%E7%90%86%E5%B9%B3%E5%8F%B0))。

在建仓预审前，开发者需先在[TPC治理平台](https://compass.gitee.com/)进行孵化报告申请以及孵化项目申请，生成完对应的报告后即可上TPC_SIG例会上进行预审。其主要步骤如下：

**1.** [孵化报告申请](https://gitcode.com/openharmony-tpc/docs/blob/master/tpc-governance-platform-user-guide.md#%E5%AD%B5%E5%8C%96%E9%A1%B9%E7%9B%AE%E6%8A%A5%E5%91%8A%E7%94%B3%E8%AF%B7)

**2.** [孵化项目申请](https://gitcode.com/openharmony-tpc/docs/blob/master/tpc-governance-platform-user-guide.md#%E5%AD%B5%E5%8C%96%E9%A1%B9%E7%9B%AE%E7%94%B3%E8%AF%B7)

**3.** 风险项澄清：

填写孵化项目申请时，针对孵化报告中的风险项，必须澄清项是需要开发者去澄清的，否则相关的评审无法通过，会导致此申请无法正常走到TPC_SIG评审阶段。具体如下所示：

&nbsp;![风险项](../imgs/risk_display.png)

&nbsp;![风险澄清](../imgs/risk_explain.png)

当所有必须澄清的风险项澄清后，等待各领域负责人进行评审(各领域包含：TPC_SIG leader, 领域 committer, 合规专家, 法务专家)。评审通过后，即可拿此份(在线)报告上TPC_SIG例会进行预审。

**4.** TPC_SIG例会申请

- 申请地址：[OpenHarmony-TPC例会议题申报](https://docs.qq.com/sheet/DQUFYQmtCRU13aXpw?tab=z6d3qj)
- 准备材料：孵化项目申请报告。
- 例会时间：每周四上午9:00-12:00

### 架构SIG评审

1. 议题申报
- 议题申报地址：[架构sig议题申报](https://shimo.im/sheets/StzhuFkEk38enrnl/MODOC)。
  
  如组建诉求有应用方，建议议题参与人带上应用方责任人邮箱并通知其参与会议。

- 会议召开时间: 每周二上午9:00-12:00

  议题申报必须是在上一周周日下班前完成并将材料发送给议题收集人yangna3@huawei.com 。

2. 材料准备

- 材料请参照：[模板](https://gitee.com/openharmony/community/blob/master/sig/sig_architecture/meetings/repository_review_template.pptx)
- 材料需重点说明三方库的场景以、价值以及系统是否有对应的能力等。
- 如果该组件涉及到是否可以回合上游社区，需要有与上游社区沟通记录。
- 选型部分以TPC治理平台孵化报告为主即可。
- TPC_SIG会议预审纪要(当前以邮件的纪要方式为准)。

### sig建仓电子流填写

当架构sig评审通过后，开发者即可登录OpenHarmony 数字化平台进行建仓申请。

1. [登录OpenHarmony数字化平台](http://ci.openharmony.cn/workbench/cicd/codecontrol/list) <br>
   &nbsp;![登录](../imgs/ci_login1.png)
   &nbsp;![登录](../imgs/ci_login2.png)

2. 选SIG管理下的SIG仓申请     <br>
    建仓具体步骤如下图所示：    <br>
    &nbsp;![建仓步骤](../imgs/warehouse_create_step.png)
3. SIG建仓内容填写    <br>
    &nbsp;![建仓内容填写](../imgs/warehouse_infomations.png)  <br>
    ***建仓申请通过了构架SIG评审后，会议纪要会上传到:https://lists.openatom.io/hyperkitty/list/dev@openharmony.io/, 通过该网址按时间搜索到具体的纪要信息***
4. 填写完后后提交申请，可以通过`审批人`一栏联系当前的审批人进行审批，审批通过后仓库自动建成。
