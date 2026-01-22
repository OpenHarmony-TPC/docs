# OpenHarmony-TPC Code License Guide

This document specifies the guidelines and rules for the licensing of code distributed in OpenHarmony-TPC.

## Definitions

1. **Original code**: source code independently created and written by contributors. This type of code does not contain any third-party code of other individuals, legal persons, and other organizations.
2. **Derivative work code**: code modified or derived by contributors based on upstream open source software, including adaptations such as language rewrites or functional enhancements (new or modified features and files).
3. **Upstream software**: basic software on which contributors create derivative works, which is generally open-source.

## OpenHarmony-TPC License Guide

In principle, the code contributed to the OpenHarmony-TPC project must be source code, and its distribution must be carried out under an open source license approved by the Open Source Initiative (OSI).

1. For original code, Apache License 2.0 (Apache-2.0) is recommended.

2. For the derivative work code, contributors **must review and determine** whether the upstream software license allows open source contributions to the derivative work code and which license is allowed. The following table illustrates the rules and guidance for the preceding review and determination.

   | Upstream Software License Type        | Example                                     | Whether Derivative Works and Open Source Contributions Are Allowed| License for Derivative Works                                    | Recommended License for Derivative Works                                |
   | -------------------------- | ----------------------------------------- | -------------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
   | Permissive license        | MIT/BSD/ISC/Apache2.0                  | Yes                                                | Usually unlimited.                                      | Apache License 2.0 or the original open source license of the upstream software               |
   | Weak copyleft license     | MPLv2/CDDL/EPLv2/LGPLv2      | Yes                                                | Limited in most cases.| Original open source license of the upstream software                                      |
   | Copyleft license          | GPLv2/GPLv3                 | Yes                                                | Limited in most cases.| Original open source license of the upstream software                                      |
   | Special license/Proprietary license   | EULA/SSPL/Elastic license/BSL| Special assessment is required.                                        | Special assessment is required.                                                  | Special assessment is required.                                                  |
   | Multiple licenses| /                                         | Special assessment is required.                                        | Special assessment is required.                                                  | Special assessment is required. The recommended rules are as follows:<br>1. If all licenses are permissive licenses, Apache License 2.0 is recommended.<br>2. If multiple licenses contain the (weak) copyleft license, this license is recommended.|

​	**NOTE**
  1. For ease of understanding, the copyleft license in the table refers to the strong copyleft license, which clearly requires that all derivative works must be published and spread under the same license terms as the original work.
 	 <br>
  2. If the upstream software license is Apache 2.0, the derivative works cannot use the GPLV2 license.

## Upstream Software License Selection Guide

##### Introduction: Selecting a License

1. Use the [license identification tool](https://compliance.openeuler.org/lvmeng-show) to determine whether the upstream software uses the standard license. For non-standard or variant licenses, you need to assess on your own whether the obligations stipulated can be fulfilled.
2. Identify whether the upstream software contains dependent components and record the licenses of these components.
3. In cases of multiple licenses, identify the applicable license based on the actual use scenario.
4. Determine the type of the identified license and analyze its compatibility with the project license. You are advised to use open-source software with permissive licenses for reference or adaptation. For software under weak copyleft licenses, you should review the rationality of the software based on the actual application scenario in the selection phase. You are not advised to use the upstream software under licenses that restrict commercial use or contain unreasonable obligations.
5. If you have any questions, explore the following options. a. Consult Huawei Legal Affairs Dept to obtain professional license interpretation. b. Communicate with the compliance SIG in the OpenHarmony community and submit issues to seek answers and guidance.

##### Development

1. When introducing new upstream open-source software during development, refer to [Rules for Selecting Licenses](#####introduction-selecting-a-license).
2. Original code: Apache License 2.0 (Apache-2.0) is recommended.
3. Derivative work code:

​	   a. Function adaptation

​		1. File modification: Retain the complete license and copyright information of the original upstream software.

​		2. New files: All new files must follow the licensing rules in the guidance table to ensure project compliance.

​		3. Language rewriting: Retain the original upstream software license information, specify the rewriter in the copyright header, and add "base on (upstream software information)".

​			For example, if the test.ets file is derived from the upstream test.java file, the license and copyright header are written as follows:

```
/* xxx-License-Identifier: SBD-2.0 */
/**
* CopyRight (c) 2024 zhangsan <zhangsan@abc.com>
*
* Based on test.java originally written by
* CopyRight (C) 2010 lisi <lisi@xtz.com>
**/
```



##### Publishing: Complying with Specified Rules

1. Open-source obligation fulfillment: Strictly comply with the requirements of the selected license (especially the copyleft license) when releasing a version. The requirements include but are not limited to providing complete source code, clear open source software usage statement, and listing all components and their corresponding license information, ensuring that the copyright and license statements are consistent with those of the upstream software.
2. License compatibility assessment: Access license compatibility risks before version release to ensure that the licenses of components in the project are compatible with each other.
