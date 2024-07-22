# 背景介绍
为了构建OpenHarmony 北向应用三方库的可持续发展生态，持续发掘和孵化具备发展潜力的 TPC（Third Party Component以下简称TPC）项目及其团队，OpenHarmony社区打造TPC项目的孵化器和优选平台，为开发者项目发展和社区管理提供治理方案和工程方案的辅导和支撑，整体框架见图1。当前平台原型和部分特性逐步开放使用，该文档用于相关操作说明。

<p align="center">
  <img src="./imgs/tpc-goverance-frawork.png" alt="Description" width="600"/>
</p>

<p align="center">图1 TPC治理整体框架</p>

# TPC治理平台
平台原型当前基于开源项目[OSS-Compass](https://compass.gitee.com/)构建，OSS-Compass是为开源社区健康、生态分析提供的公共SaaS平台，收集多种平台大量开源项目数据，能够更好的帮助OpenHarmony TPC治理完成选型评估、开发监控、生命周期维护等任务。

TPC治理相关功能作为模块在OSS-Compass Saas平台对外提供服务，当前仅面向受邀请开发者/组织试用，用户可登陆平台后选择对应导航栏或者点击[链接](https://compass.gitee.com/oh)进入，见图2。

<p align="center">
  <img src="./imgs/oss-compass-navigation-bar.png" alt="Description" width="600"/>
</p>

<p align="center">图2 OSS-Compass平台导航栏</p>

用户登陆后导航栏无**OpenHarmony**条目，说明账户不在初始开放名单中，对于第一次登陆OSS-Compass平台的用户不可见该栏目也是如此，请通过邮件发送账户信息（昵称和邮箱，获取方式见[查看账户信息](#查看账户信息)章节）以及申请原因到 yinyuancao@163.com 或 lishengbao147@gmail.com，我们将尽快处理并反馈您结果。

# 平台使用指导
部分用户可能未接触过OSS-Compass平台，以及新增OpenHarmony治理模块，本章节将依次对相关操作进行说明，用户可按照个人需求跳转到对应小节，不会对整体内容理解产生影响。

## 平台注册
用户可通过访问[OSS-Compass主页](https://compass.gitee.com/)后选择**登陆**（ 见图3） ，或者直接访问[OSS-Compass登陆](https://compass.gitee.com/auth/signin)进入相关页面，当前平台用户注册仅支持直接以Github、Gitee账户登陆后自动完成注册（见图4），如您无以上平台账户请前往对应平台注册。

<p align="center">
  <img src="./imgs/oss-compass-navigation-bar-all.png" alt="Description" width="600"/>
</p>

<p align="center">图3 OSS-Compass平台导航栏(含右侧)</p>


<p align="center">
  <img src="./imgs/oss-compass-signin.png" alt="Description" width="300"/>
</p>

<p align="center">图4 OSS-Compass登陆</p>

选择对应平台登陆按钮后将跳转到相应平台完成鉴权，通过后将自动跳转回OSS-Compass用户界面。Github与Gitee鉴权/登陆界面见图5，图6，注意，当您选择通过登陆自动创建OSS-Compass账户是代表您同意OSS-Compass的《使用条款》和《隐私协议》，建立您在选择登陆平台和账户前在登陆界面点击相关文件仔细阅读内容中条款，无异议后再进行登陆动作。三方登陆鉴权时我们仅获取您第三方账户基本信息，相关数据我们将严格按照上述文件规定场景使用，不会用作其他用途。

<p align="center">
  <img src="./imgs/tpc-github-signin.png" alt="Description" width="300"/>
</p>

<p align="center">图5 Github登陆/鉴权</p>


<p align="center">
  <img src="./imgs/tpc-gitee-signin.png" alt="Description" width="600"/>
</p>

<p align="center">图6 Gitee登陆/鉴权</p>

## 查看账户信息
你可以直接通过登陆后导航栏中用户头像下**账户设置**或者[User Profile](https://compass.gitee.com/settings/profile)链接直接查看用户信息，见图7。

<p align="center">
  <img src="./imgs/oss-compass-profile.png" alt="Description" width="600"/>
</p>

<p align="center">图7 OSS-Compass账户设置</p>

## 沙箱（孵化准备）项目
## 孵化项目
### 孵化项目报告申请
当您需要申请将相关项目进入OpenHarmony TPC孵化项目时，您需要先完成项目报告申请，你可按照**TPC治理-孵化项目-报告申请**路径进入相关页面，见图8：

<p align="center">
  <img src="./imgs/incubation-report-application.png" alt="Description" width="600"/>
</p>

<p align="center">图8 孵化项目报告申请</p>

相关字段带'*'星号为必填，字段解释如下：  
| **字段** | **描述** | **是否必选** |  
|-------|-------| ------ |
| 软件名称 | 待生成报告项目名称 | 是 |
| 所属领域 | 根据软件性质选择对应领域分类，可选UI、数据库、网络协议等 | 是 |
| 开发商 | 软件厂商或者作者信息，个人项目提供代码托管平台ID | 是 |
| 官网地址 | 软件官方网站，无单独介绍网站可填写源码地址 | 是 |
| 编程语言 | 软件主要编程语言，提供代码行数占比最高的编程语言 | 是 |
| 源码地址 | 软件源码地址，优选提供Github、Gitee等主流代码托管平台地址 | 是 |
| 引入方式 | 提供软件引入方式，可为Java库适配、JS/TS适配、C/C++库移植和参考 | 是 |
| 漏洞响应机制 | 提供软件对应漏洞反馈、响应服务链接 | 是 |

填写完相关字段后点击**提交**按钮将跳转到**申请列表界面**。

### 孵化项目报告查看
完成报告提交后可在**TPC治理-孵化项目-申请列表**查看申请报告和历史报告状态，见图9： **生成中**表示项目正在分析，**生成成功**表示报告已生成，可点击查看报告详情，见图10。

<p align="center">
  <img src="./imgs/incubation-report-list.png" alt="Description" width="600"/>
</p>

<p align="center">图9 孵化项目报告列表</p>

<p align="center">
  <img src="./imgs/incubation-report-details.png" alt="Description" width="600"/>
</p>

<p align="center">图10 孵化项目报告详情</p>

**注：** 当前平台提供**基础信息修改**能力，用户可在报告详情界面基础信息栏点击右上角修改按钮直接修正信息，当前仅支持软件名称、领域、开发商等基础信息修改，且要求相关修改人员具有报告管理权限（通常为报告提交人）。如您在基础信息栏目未见修改按钮，说明您不具备此报告的修改权限，可联系报告提交人操作。

### 孵化项目申请
完成孵化项目报告生成后，可进行孵化项目申请，可按照**TPC治理-孵化项目-选型申请**路径进入申请界面，见图11：

<p align="center">
  <img src="./imgs/incubation-project-application.png" alt="Description" width="600"/>
</p>

<p align="center">图11 孵化项目申请界面</p>

点击选择软件选择对应报告：

<p align="center">
  <img src="./imgs/incubation-project-application-report-choose.png" alt="Description" width="600"/>
</p>

<p align="center">图12 孵化项目申请报告选择界面</p>

选择报告后完成提交需进一步补充孵化周期、需求来源、建仓等信息，相关内容均为必填：

<p align="center">
  <img src="./imgs/incubation-project-application-info.png" alt="Description" width="600"/>
</p>

<p align="center">图13 孵化项目申请信息填写</p>

完成相关信息填写后提交申请将跳转至Gitee仓库**OpenHarmony-TPC/docs**创建Issue，Issue内容已根据社区所填内容自动生成，再次检查无误后可直接点击创建Issue按钮：

<p align="center">
  <img src="./imgs/incubation-issue-create.png" alt="Description" width="600"/>
</p>

<p align="center">图14 孵化项目申请Issue创建</p>

Issue完成创建后，TPC SIG Leader和申请项目对应垂域Committer将收到邮件通知。