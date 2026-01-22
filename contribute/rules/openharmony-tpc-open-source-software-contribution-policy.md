# OpenHarmony-TPC Open-Source Software Contribution Policy

## Purpose

The OpenHarmony-TPC community contains a large amount of third-party open-source software that is adapted to OpenHarmony and gathers a lot of developers from around the world. To ensure the overall quality of the OpenHarmony open-source software, this guide is specially formulated for your reference.

## Basic Principles for Software Adaptation

For easier maintenance and evolution, comply with the following principles when adapting third-party open-source software:

1. Make sure the software comes from a clearly defined upstream community.
2. Provide a sound reason for software adaptation. If the software to be adapted already exists in the OpenHarmony or OpenHarmony-TPC project, reuse it to avoid maintenance complexity caused by coexistence of multiple versions.
3. Make sure the software can be correctly built on OpenHarmony. If the running or build of the software depends on a component that cannot be adapted, the software cannot be adapted.
4. **The adapted software includes non-hosted source code (without any modification to upstream open-source software) and hosted source code (with intrusive modifications such as language rewriting and function adaptation to upstream open-source software).**
   - For software whose source code is not hosted but needs demo code to demonstrate its capabilities, the demo code must be displayed in source code mode. Name the folder as `softwareName_demo`, in which the software name must be the same as that on the official website, and store the software in the [openharmony_tpc_samples](https://gitcode.com/openharmony-tpc/openharmony_tpc_samples) repository.
   - For software whose source code needs to be hosted, place it in an independent code repository named `ohos_softwareName`, in which the software name must be the same as that on the official website. If the software uses some capabilities of multiple open-source software, add the open-source information of the software to the **README.OpenSource** file.
5. Retain the license and copyright information of the upstream software. Do not modify the original license and copyright information of the third-party open-source software.
6. Do not adapt any software version that has not been officially released, for example, the Beta version.
7. Do not adapt any software version that has high-risk vulnerabilities and does not provide solutions.
8. **If you need to modify the third-party library of the upstream software, ensure that the new code meets the license requirements of the software. Retain the original license for the modified files and use the same license for the new files (recommended).**
9. Provide the **README.OpenSource** file in the root directory of the software repository. Include the following information in the file: upstream software name, license, license file location, version, upstream community address of the corresponding version, software maintenance owner, function description, and introduction reason.
10. **If the adapted software depends on other open-source software, do not nest the passively dependent software in the subdirectory of the software you introduce. Instead, remove all dependent software items from the software you introduce. If you nest the dependent software, the same software may have multiple versions, security vulnerabilities in earlier versions may fail to be resolved in a timely manner, and open source compliance issues may arise.**
    - If the dependent software does not require source code hosting, use the **ohpm** or **submodule** command to import the software.
    - If the dependent software requires source code hosting, place the software in an independent code repository and name this repository as **ohos_*dependentSoftwareName***. The original software can be introduced using the **ohpm** or **submodule** command.

## Software Adaptation Check

| Check Item        | Description                                                        |
| -------------- | ------------------------------------------------------------ |
| Normalization        | 1. Check whether the software exists in the OpenHarmony or OpenHarmony-TPC community. In principle, existing software is not adapted again.|
| Source      | 1. Check whether the software is downloaded from its official website or source specified on the official website.       |
| Community activeness      | 1. Do not adapt software from a community or organization that notifies users of software maintenance termination by releasing a bullet, modifying the software repository status, or moving the software repository in a specified directory.<br>2. Do not adapt software from an individual, a small community, or an organization that has not released a version (either official or test version) within two years, does not have a clear version roadmap, or does not respond to any valid bug or pull request in the community. Popular communities with more than 10,000 forks or stars are recommended.<br>3. Do not adapt software from a community that is not longer maintained or does not respond to any operating status related issue or email for more than half a year.|
| Security vulnerability      | 1. Search for disclosed security vulnerabilities in the industry, and check whether solutions are provided if there are high-risk vulnerabilities in the software. |
| Software name| 1. Name the repository in the format of **ohos**_***softwareName***, where ***softwareName*** must be the same as the official name.<br>2. Do not use the sub-module name of the software as the software name.|
| Official website information      | 1. Describe the official website of the software in the request. If there is no official website, provide the project URL on a mainstream code hosting platform. Dot not use the hosting library addresses such as Maven, mvnrepository, and SpringSource.<br>2. Provide the official download address of the software version source package for traceability. If a binary package is required, provide the official download address of the binary package.|
| License   | 1. Check whether the software to be adapted has a license.<br>2. Check whether the imported license is consistent with the license of the corresponding version on the official website of the software.<br>3. Exercise caution when adapting open-source software with high-risk licenses. Before adapting the software, fully evaluate the risk and attach the analysis conclusion in the request.|
