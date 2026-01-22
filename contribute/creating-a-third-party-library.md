# Creating a Third-Party Library
To create an OpenHarmony third-party library, you are advised to use [DevEco Studio](https://developer.huawei.com/consumer/en/deveco-studio/) and add the environment variables of the ohpm tool to the environment variable *PATH*.

## Creation
### Method 1: Creating a Module on DevEco Studio
In the existing application project, select the **Static Library** template to create a module,
and complete the information of **oh-package.json5**, in which the bundle name and version should be filled in based on site requirements.

![img](../imgs/create_byide.png)


### Method 2: Using the ohpm Command
Run the **ohpm init** command to create an **oh-package.json5** file, in which the bundle name and version should be filled in based on site requirements.
![img](../imgs/create_byconsole.png)

## Completing oh-package.json5
**oh-package.json5** describes the metadata of a third-party library to be published to the OpenHarmony Third-Party Library Repository.

An **oh-package.json5** file contains:
- Third-party libraries that your project depends on
- Third-party library versions that can be used in the project, which are specified according to semver

Description of fields in oh-package.json5
![img](../imgs/oh-package.json5_EN.png)

## Compiling and Packaging an HAR
When the development of a HAR module is complete, select the module name and choose **Build** > **Make Module *${libraryName}*** on the menu bar to compile and build the module into an HAR. The HAR can be referenced by other modules of the same project or be uploaded to the ohpm repository for access by other developers. If some source code files do not need to be packed into the HAR/HSP, create an .ohpmignore file to configure these files to be ignored.
