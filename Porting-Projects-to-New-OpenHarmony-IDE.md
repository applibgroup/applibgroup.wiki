# 1. Download and Install OpenHarmony DevEco studio

For hvigor compile, we need to use **DevEco Studio 3.0 Beta3** for **OpenHarmony** i.e. - _devecostudio-windows-tool-3.0.0.900_ with **SDK-8 (API version-8)**.

For downloading IDE and setup SDK, Please refer below Link: [https://github.com/applibgroup/applibgroup/wiki/HarmonyOS-Environment-Setup](https://github.com/applibgroup/applibgroup/wiki/HarmonyOS-Environment-Setup)

# 2. Porting from Old structure to New Structure

> Note: Only **JavaScript** and **ExtenedTypeScript** projets are eligible for porting to new OpenHarmony IDE.

2.a Create a new Project. Go to **File->New->Create Project**

<img src="https://github.com/applibgroup/applibgroup/blob/main/image_resources/porting_projects_to_new_OpenHarmony_IDE/CreatingProject.jpg">

<br>
2.b Select **Empty Ability**:

<img src="https://github.com/applibgroup/applibgroup/blob/main/image_resources/porting_projects_to_new_OpenHarmony_IDE/EmptyAbility.jpg">


2.c Give project name then select **UI Syntax: JS/eTS** (as per the source project) and **Compatible** and **Compile API: 8**.

<img src="https://github.com/applibgroup/applibgroup/blob/main/image_resources/porting_projects_to_new_OpenHarmony_IDE/UISyntaxAPI.jpg">


2.d Copy all **.js, .css, .html, .ets, .java** file from old project to new project one by one.

<img src="https://github.com/applibgroup/applibgroup/blob/main/image_resources/porting_projects_to_new_OpenHarmony_IDE/CopyingCodingFiles.JPG">


2.e After copying all code related file, Compile the project. Go to **build -> Build Hap(s)/APP(s) -> Build Hap(s)**

<img src="https://github.com/applibgroup/applibgroup/blob/main/image_resources/porting_projects_to_new_OpenHarmony_IDE/CompilingVerbal.jpg">


2.f After compilation check result. If any error is there then fix it and again compile the project as Step: **2.e**


# 3. Importing any OpenHarmony project developed in Old IDE

3.a Extract your existing project somewhere in your drive.

<img src="https://github.com/applibgroup/applibgroup/blob/main/image_resources/porting_projects_to_new_OpenHarmony_IDE/Extraction.jpg">


3.b Open existing project with your DevEco Studio.

<img src="https://github.com/applibgroup/applibgroup/blob/main/image_resources/porting_projects_to_new_OpenHarmony_IDE/OpeningProject.jpg">


3.c After opening it with new IDE, it will sync some local properties like: (If there will be mismatch in path)
> SDK path
> Node JS path

<img src="https://github.com/applibgroup/applibgroup/blob/main/image_resources/porting_projects_to_new_OpenHarmony_IDE/PathMismatch.jpg">


3.d DevEco will also automatically run below command while importing project and download the required contents for the project.

_npm install --fetch-retry-mintimeout=10000 --fetch-retry-maxtimeout=15000 --fetch-retries=1_

<img src="https://github.com/applibgroup/applibgroup/blob/main/image_resources/porting_projects_to_new_OpenHarmony_IDE/NPMInstall.jpg">


* Node_modules was the content added to the project by executing above command.

<img src="https://github.com/applibgroup/applibgroup/blob/main/image_resources/porting_projects_to_new_OpenHarmony_IDE/NodeModule.jpg">


3.e After successful importing of project, Go to **build -> Build Hap(s)/APP(s) -> Build Hap(s)**

<img src="https://github.com/applibgroup/applibgroup/blob/main/image_resources/porting_projects_to_new_OpenHarmony_IDE/CompilingRoundETS.jpg">

* This will compile the whole project and will give you the result like below:

<img src="https://github.com/applibgroup/applibgroup/blob/main/image_resources/porting_projects_to_new_OpenHarmony_IDE/CompileResult.jpg">


# Important Notes:

1. Emulators are not available in this version of **DevEco Beta 3 (900 version)**, So please use previewer to verify your changes.

1. Include copyright in all new **JS/eTS/Java** files.

1. Format code in all files using **Ctrl + Alt + L**.

1. Make sure to copy ReadMe.md and LICENCE file from your old project to new project. If ReadMe and LICENCE file is not there in old project, then prepare one for new project. 

**Sample:** [ReadMe.md](https://github.com/applibgroup/GBSlideBar/blob/main/README.md) & [LICENSE](https://github.com/applibgroup/GBSlideBar/blob/main/LICENSE)
