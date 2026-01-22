# Porting a Third-Party JavaScript Library

## Step 1: Selecting a JS/TS Library

OpenHarmony applications are developed based on ArkTS. Therefore, you are advised to develop OpenHarmony third-party libraries based on well-developed JS/TS open-source third-party libraries. Generally, you can search for libraries with a large number of stars and forks and friendly open-source protocols on GitHub or NPM by feature and language.

## Step 2: Scanning the Third-Party Library to Check Whether the Library Depends on the Built-in Node.js/Web Module

The APIs in the OpenHarmony development framework are not fully compatible with the built-in APIs of V8 engine during runtime. Therefore, you are advised to use [js-e2e](https://gitee.com/chenwenjiehw/js-e2e/tree/master/js-compatibiitiy) to scan the third-party library and check whether there are Node.js/Web built-in module dependencies. js-e2e is encapsulated based on ESlint. It can analyze the dependency of the JS library code on the built-in modules and objects of Node.js and Web and the ES-compatible standard version. By using this tool, you can quickly determine whether the library depends on the built-in modules of Node.js or Web.
If there is no dependency, you can port the library easily. If there are a large number of dependencies, you may need to fork the source library code, perform intrusive modification, or check whether there are more suitable third-party libraries.
Note that the direct and indirect dependencies in the **package.json** file also need to be scanned because all dependent components need to be published to the OpenHarmony third-party library repository. You are advised to run the **npm install** command to download all dependent code and scan the code to view the result.

## Step 3: Running XTS Test Cases to Verify the Availability of All Exposed APIs

For non-UI libraries, XTS cases are used to verify and ensure that exposed APIs are available on OpenHarmony. You are advised to copy the source code of the third-party library to DevEco Studio, use the unit test cases of the source library to connect to the ROM device of the OpenHarmony system, and perform unit tests to check whether the library can run properly on OpenHarmony.

Copy the source code to **src/main/ets** and the test code to **src/ohosTest/ets**.

Import the test cases of the source database to the **Ability.test.ets** file.

The JS or TS assertion API is different from that of OpenHarmony. Therefore, you need to manually modify the assertion in the test cases. The following table illustrates the OpenHarmony assertion APIs.

|  API  | Description |
|  ----  | ----  |
| assertClose  | Checks whether the proximity between the actual value and the expected value (0) is the expected value (1).|
| aassertContain    | Checks whether the actual value contains the expected value.|
| aassertEqual    | Checks whether the actual value is equal to the expected value.|
| aassertFail    | Throws an error.|
| aassertFalse    | Check whether **actualvalue** is **false**.|
| aassertTrue    | Checks whether **actualvalue** is **true**.|
| aassertInstanceOf    | Checks whether the actual value is of the type specified by the expected value.|
| aassertLarger    | Checks whether the actual value is greater than the expected value.|
| aassertLess    | Checks whether the actual value is less than the expected value.|
| aassertNull    | Checks whether the actual value is **null**.|
| aassertThrowError    | Checks whether the error thrown by the actual value is the expected value.|
| aassertUndefined    | Checks whether the actual value is **undefined**.|

For details, see the unit [test cases](https://gitcode.com/openharmony-tpc/openharmony_tpc_samples/tree/master/jsDiffDemo/entry/src/ohosTest/ets/test) in the diff library.

Run the test cases based on the corresponding assertions to check whether the unit test cases of the source database are passed. If the test is passed, there is a high probability that the library can run on OpenHarmony.

If the test fails, perform the following operations to locate and rectify the issue: 
1. Check whether the API invoking of the test code is correct.

2. If the issue is caused by the built-in modules of Node.js or Web, use the OpenHarmony SDK instead.

3. If the system does not support dynamic functions such as **eval()**, the implementation needs to be changed.

4. For system API differences, you are advised to submit an issue in the OpenHarmony repository on Gitee or describe the issue on the OpenHarmony Developer Forum.

## Step 4: Standardizing the Source Code Directory Structure and Opening the Source Code to Gitee/GitHub

Standardize the source code directory structure by referring to the directory of the Axios third-party library.

```shell
|---- axios
|     |---- AppScrope                   # Sample code folder
|     |---- entry                       # Sample code folder
|     |---- hvigor                      # Project configuration 
|     |---- screenshot                  # Screenshot
|     |---- lottieArkTS                 # Project configuration
|     |---- axios                       # Third-party library folder (named as the library name)
|           |---- build                 # Packaged file of the axios module
|           |---- src                   # Module code
|                |---- ets/components   # Module code
|                     |---- lib         # Core code of the axios network request
|                     |---- sandbox     # Sample code of the axios network request
|                     |---- templates   # Core code of the axios network request
|                     |---- index.d.ts  # Type definition of the axios APIs
|            |---- index.js             # Entry file
|            |---- index.d.ts           # Declaration file
|            |---- *.json5              # Configuration file
|     |---- README.md                   # Readme file that includes function description, usage, API description, and constraints
|     |---- README.OpenSource           # Open source description
|     |---- CHANGELOG.md                # Changelog
```
