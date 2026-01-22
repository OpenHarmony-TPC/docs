# Contributing a Third-Party Library to OpenHarmony-TPC

## Overview

The process of contributing a third-party library to [OpenHarmony-TPC](https://gitcode.com/openharmony-tpc) is as follows.

![Co-construction process](../imgs/tpc_contribute_process.png)

According to the preceding process, co-contributors need to apply for SIG repository creation, gated check-in permission, and SIG incubation and graduation. This document describes detailed application procedures.

## OpenHarmony-SIG Repository Creation

For details, see [Applying for Repository Creation on OpenHarmony-TPC](./tpc_sig_apply.md).

## Gated Check-in Configuration

  Gated check-in is one of the key means to ensure that the code meets quality requirements. It mainly includes code compilation, static check, security check, open source check, and sensitive word or copyright scanning.<br>
  The procedure for applying for the gated check-in permission is as follows:

  1. Create an XML configuration file for the third-party repository in the [manifest](https://gitcode.com/openharmony-sig/manifest) repository of OpenHarmony-sig.
  2. Log in to the [OpenHarmony Digital Collaboration Platform](http://ci.openharmony.cn/workbench/cicd/codecontrol/list) and choose **SIG Management** > **Pipeline** to create a pipeline on the **My pipeline** page, as shown in the following figure.<br>
    &nbsp;![Gated check-in](../imgs/pipeline_process_info1.png)
    &nbsp;![Gated check-in](../imgs/pipeline_process_info2.png)

    The preceding figure shows the content to be filled in for requesting the gated check-in permission. Retain the default content for other parts. Precompilation command for the OpenHarmony-TPC open-source third-party library:

    ```shell
    rm -rf cicd && git clone https://gitcode.com/openharmony-sig/cicd.git -b tpc_compile && chmod 777 cicd/js/* && ./cicd/js/prebuild.sh ${PR_URL}
    ```

    Compilation command:

    ```shell
    ./cicd/js/build.sh ${PR_URL}
    ```

  3. Wait for pipeline approval.
    After the pipeline is submitted, you can view the approver in the `Approver` column and contact the approver to process the application.

  After the pipeline is approved, the gated check-in of the repository can run properly.

## OpenHarmony-SIG Incubation and Graduation

If the third-party library has complete functions and meets the requirements in the [graduation review checklist](https://gitcode.com/openharmony/community/blob/master/sig/sig_qa/guidance_for_incubation_project_graduation.md#graduation-review-checklist), you can apply for incubating the third-party library to the OpenHarmony-TPC community.
The incubation process includes:

- Incubation pre-review<br>
  The incubation pre-review meeting is scheduled every Tuesday morning. The steps of the incubation preview are as follows:
  1. [Apply for a review](https://gitcode.com/will_delete_OH_20250511/community/blob/master/zh/sig_governance.md#232-%E7%94%B3%E8%AF%B7%E8%B4%A8%E9%87%8Fsig%E5%AD%B5%E5%8C%96%E5%87%86%E5%87%BA%E8%AF%84%E5%AE%A1). Each review application must be submitted before last Sunday.
  2. Prepare pre-review materials. (Check whether there are known issues during repository creation, and ensure that these issues have been resolved before the review.) You can refer to the [pre-review material template](https://gitcode.com/openharmony/community/blob/master/sig/sig_architecture/meetings/repository_review_template.pptx).
- Approval review<br>
  After the incubation pre-review is passed, apply for the quality SIG incubation approval review. The meeting is scheduled in the afternoon of each Tuesday.
  1. [Apply for a review](https://gitcode.com/will_delete_OH_20250511/community/blob/master/zh/sig_governance.md#23-%E4%BB%93%E5%BA%93%E5%AD%B5%E5%8C%96%E5%87%86%E5%87%BA).
  2. Prepare incubation approval materials by referring to [Graduation Review Checklist](https://gitcode.com/openharmony/community/blob/master/sig/sig_qa/guidance_for_incubation_project_graduation.md#graduation-review-checklist).
  3. The `code check report`, `OAT scanning report`, `Foss license scanning report`, `documentation standardization scanning report`, `vulnerability scanning report`, `virus scanning report`, and `XTS test report` are preferentially obtained from the incubation approval process on the OpenHarmony Digital Collaboration Platform. If the reports fail to be obtained, use other methods.

- CI platform incubation approval application<br>
   After the approval review is passed, you can log in to the [OpenHarmony Digital Collaboration Platform](http://ci.openharmony.cn/workbench/cicd/codecontrol/list) to submit an incubation approval e-flow. The procedure is as follows:
   1. Log in to the [OpenHarmony Digital Collaboration Platform](http://ci.openharmony.cn/workbench/cicd/codecontrol/list).
   2. Choose **SIG Management** > **Incubation Report** > **My incubation report** > **Create an incubation report**.

      &nbsp;![Incubation approval selection](../imgs/warehouse_create_step_en.png)

   3. Fill in the incubation report.

      &nbsp;![Incubation report 1](../imgs/incubate_content1.png)
      &nbsp;![Incubation report 2](../imgs/incubate_content.png)

## Merging the Repository to OpenHarmony-TPC

After the third-party repository is successfully incubated, it is automatically merged into OpenHarmony-TPC.

## References
