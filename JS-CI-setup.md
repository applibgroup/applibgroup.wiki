I. Configure project on Sonar Cloud
Open https://sonarcloud.io/organizations/applibgroup/projects as admin

1. For New Projects
Press '+' button near profile icon > Analyze new project
![image](https://user-images.githubusercontent.com/92848469/159669226-a570d6e0-1857-4674-a741-9f9fd831d7c3.png)




Select a project in applib group repo > Set Up
![Screenshot](https://user-images.githubusercontent.com/92848469/159671219-5710bad0-eadd-47b4-94aa-e8ef39b0d27b.PNG)




With GitHub actions > Under GitHub Secret, Copy the Name and Value Fields
![Screenshot1](https://user-images.githubusercontent.com/92848469/159680845-49b07a12-4333-492d-8ae8-2f68989bcfe0.PNG)




2. If project is already Set up
Select Project > Configure Analysis > With GitHub actions > Copy the Name and Value Fields
![image](https://user-images.githubusercontent.com/92848469/159681460-42488603-8c1d-45fe-b147-9f4541540c53.png)




3. Setup Secret in GitHub
Open https://github.com/applibgroup/Neumorphism as admin Go to Project > Settings > Secrets > New Repository Secret

![Screenshot2](https://user-images.githubusercontent.com/92848469/159682204-2aa0d729-f037-47fc-9774-8201f4370ffe.PNG)


Enter the copied values from Sonarcloud
![image](https://user-images.githubusercontent.com/92848469/159682312-299ae290-6645-4b37-a2ac-f3fc4adb6c84.png)



II. Add the changes to build.gradle
Edit build.gradle in the root directory and add the below lines of code

apply plugin: 'com.huawei.ohos.app'<br>
apply plugin: "org.sonarqube"<br>

ohos {<br>
&nbsp;&nbsp;&nbsp;compileSdkVersion 6<br>
}<br>
<br>
buildscript {<br>
&nbsp;&nbsp;&nbsp;repositories {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;maven {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;url 'https://repo.huaweicloud.com/repository/maven/'<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;maven {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;url 'https://developer.huawei.com/repo/'<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;dependencies {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;classpath 'com.huawei.ohos:hap:3.0.3.4'<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;classpath 'com.huawei.ohos:decctest:1.2.6.0'<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;classpath "org.sonarsource.scanner.gradle:sonarqube-gradle-plugin:3.3"<br>
&nbsp;&nbsp;&nbsp;}<br>
}<br>
<br>
allprojects {<br>
&nbsp;&nbsp;&nbsp;repositories {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;maven {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;url 'https://repo.huaweicloud.com/repository/maven/'<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;maven {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;url 'https://developer.huawei.com/repo/'<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;}<br>
}<br>
<br>
sonarqube {<br>
&nbsp;&nbsp;&nbsp;properties {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;property "sonar.projectKey", "applibgroup_neumorphism"<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;property "sonar.organization", "applibgroup"<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;property "sonar.host.url", "https://sonarcloud.io/"<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;property "sonar.sources", "entry/src"<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;property "sonar.java.binaries", "entry/build"<br>
&nbsp;&nbsp;&nbsp;}<br>
}<br>

Make sure to replace your project name and source paths accordingly

 

III. Create Github Actions workflow
After repo is created and all the code is added. click on the Actions in Project page and select "set up a work flow yourself"
![Screenshot3](https://user-images.githubusercontent.com/92848469/159683343-832040d3-bfd5-45b5-949c-0e62b051405e.PNG)




Add the below code to main.yml file 

# This workflow will build a Harmony OS project with Gradle and analyse the code using Sonar cloud.

on:<br>
&nbsp;&nbsp;&nbsp;push:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;branches: [ main ]<br>
&nbsp;&nbsp;&nbsp;pull_request:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;branches: [ main ]<br>
<br>
jobs:<br>
&nbsp;&nbsp;&nbsp;hello_world_job:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;runs-on: windows-latest<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;name: Build and Analyse<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;steps:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- uses: actions/checkout@v2<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;with:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;fetch-depth: 0<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- name: Set up JDK 11<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;uses: actions/setup-java@v2<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;with:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;java-version: '11'<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;distribution: 'adopt'<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- uses: actions/setup-node@v2<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;with:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;node-version: '14'<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- run: npm install<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- id: main<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;env:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LANG: JS<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;uses: applibgroup/HarmonyOs-build@v2.8<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- name: Upload Artifact<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;uses: actions/upload-artifact@v2<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;with:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;name: assets-for-download<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;path: build\outputs\hap\debug\phone<br>
<br>
Once committed, you can find the code in "Neumorphism/.github/workflows/main.yml"<br>

 

IV. After Every commit the build will be triggered. Click on the Actions to see the build status.

  
![Screenshot4](https://user-images.githubusercontent.com/92848469/159684046-b0b97f0c-e471-4aff-9f59-1e3d425cc333.PNG)


V. On successful run, reports generated can be viewed in Sonar Cloud under your project name.
![Screenshot5](https://user-images.githubusercontent.com/92848469/159684446-6e00b658-b00d-4b14-b66d-87bb7dfe1e85.PNG)



