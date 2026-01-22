# Publishing a Third-Party Library
## Checking for Sensitive Information
Publishing sensitive information to the OpenHarmony Third-Party Library Repository could potentially harm your users, compromise your development infrastructure, lead to costly repairs, and expose you to the risk of legal disputes. It is highly recommended that you remove any sensitive information, such as private keys, passwords, personal data, and credit card details, before publishing your third-party library.

## Preparing for Publication
1. Before publishing a third-party library, make sure you have created an account on the [OpenHarmony Third-Party Library Repository](https://ohpm.openharmony.cn/#/en/home) and have completed the [security management](https://ohpm.openharmony.cn/#/en/help/personalset).

![img](../imgs/ohpm_message_en.png)

2. Log in to the OpenHarmony Third-Party Library Repository, copy the publish code from the **Personal Center** page, and configure it to the **publish_id** field in the .ohpmrc file using the following command:

```
ohpm config set publish_id your_publish_id
```

## Publishing the HAR
Run the following command to publish the HAR, replacing *\<HAR path>* with the specific path of the HAR to be published:
```
ohpm publish <HAR path>
```
For details about how to use the **publish** command, see [ohpm publish](https://developer.huawei.com/consumer/en/doc/harmonyos-guides-V5/ide-ohpm-publish-V5).

After the publication is successful, you will receive a notification message indicating that a publication review request has been created. You can check **Messages** on the **Personal Center** page of the OpenHarmony Third-Party Library Repository to stay updated.

The following shows a notification message confirming the creation of a publication review request.

## Waiting for Approval
After the publication review request is approved, you will receive a notification message to inform you of the approval. You can check **Messages** on the **Personal Center** page to stay updated.

The following shows a notification message indicating approval of a publication review request.

![img](../imgs/ohpm_new_en.png)

## Managing Published Third-Party Libraries
Log in to the OpenHarmony Third-Party Library Repository, and choose **Personal Center** > **Package** to view the review and availability status of your published libraries.

![img](../imgs/ohpm_package_en.png)

## (Optional) Publishing a Third-Party Library to the Community

You can publish the third-party libraries to "Community-shared Libraries" in [Open-Source Third-Party Library Resources](https://gitcode.com/openharmony-tpc/tpc_resource).
