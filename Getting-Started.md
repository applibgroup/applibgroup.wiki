## Overview
#### Applibgroup encourages development of key and effective functionalities in the mobile application development space for Android and Harmony Ecosystems.
#### This Wiki provides information from where to get started and how to contribute in this community.
## Step 1: Joining the community
One of the important aspect of openSource community is communication & you can contact us [through many channels](https://github.com/applibgroup/applibgroup/wiki/Communication-Channels)

To know more about the [importance of libraries](https://github.com/applibgroup/applibgroup/wiki/Importance-of-libraries) in any eco system we have collected some wonderful articles which will help you set the direction right.

## Step2: Environment setup [HarmonyOS]
Let's start by setting up the development environment and start developing applications.
* [Download & Install IDE/SDK ](https://github.com/applibgroup/applibgroup/wiki/Harmony-OS-Environment-Setup)
* [DevEco Studio Setup](https://github.com/applibgroup/applibgroup/wiki/Harmony-OS-Environment-Setup#3-deveco-studio-download)
* [Device/Emulator Setup](https://github.com/applibgroup/applibgroup/wiki/HMOS-Environment-Setup#4-hvd-manager)

## Step3: Understanding platform [HarmonyOS] 
We created a video series to aid the developer curious about writing [HarmonyOS Application](https://www.youtube.com/watch?v=3eKRDTPaOzk&list=PLRrqeu3aCzBuyB0Fa8BS7DrVs_IeD9hO3). 

Along with these videos the  following Wiki page will help you [understand the platform](https://github.com/applibgroup/applibgroup/wiki/Android-Training--For-beginners)

We are also building [codelabs](https://codelabs.applibgroup.dev/) to help developers with samples and tutorials.

## Step4: Library selection
Before development we need to identify the library/feature which is missing in Harmony component ecosystem. Our community is continuously adding new list every week, you can either contribute for the ongoing library or start new library from the [available list](https://github.com/applibgroup/applibgroup/wiki/Current-Project-status-and-links) . Once library is identified [contact the IT-team](https://app.slack.com/client/T01JNKB67NY/C01JGEGP8AE) to setup the repository and CI pipeline for the selected library.
Before further steps we can also check and confirm Applibgroup's [Contribution guidelines](https://github.com/applibgroup/applibgroup/wiki/Contributing-Guidelines)

## Step5: Library development
Every community, platform and language will have [coding guidelines](https://github.com/applibgroup/applibgroup/wiki/Library-development-for-Harmony)  which serves as the complete definition of coding standards for source code in the Java™ Programming Language.
For developing libraries in HarmonyOS we have [library development guidelines](https://github.com/applibgroup/applibgroup/wiki/Library-development-for-Harmony), this should help Android/ios library developers to migrate to HarmonyOS 
Since HarmonyOS is closely associated or compared to Android platform [API mapping](https://github.com/applibgroup/applibgroup/blob/main/Excel_resource/Android-Ohos-Mapping.xlsx) has been made available

To help developers and to maintain coding standard in community we have integrated [Github Actions](https://github.com/applibgroup/applibgroup/wiki/IT-Setup#github-action-ci-setup) and [Sonar Cloud](https://github.com/applibgroup/applibgroup/wiki/IT-Setup#sonarcloud-and-quality-gate-setup) for code quality and security service.

For any development activity it is important to develop test code for verifying the features consistently and also repeatedly. We have created wiki to help you get started with [UT & sample Application development](https://github.com/applibgroup/applibgroup/wiki/Library-development-for-Harmony#test-the-developed-harmonyos-library). We also have a [Video tutorial](https://www.youtube.com/watch?v=rYQ6GzkPtAM) for the same.

## Step6: Raising pull request
Now that we have understood how to develop library, clean code and develop sample application its time to raise the pull request (PR) and get the code merged to community. 
Before raising the pull request please check the [developer checklist](https://github.com/applibgroup/applibgroup/wiki/Developer-Self-Check), which will help you to check the required code formatting, removing security issues and other code smells which will lead to issuing while maintaining the code.

Once PR is raise, applibgroup maintainers will start reviewing the code and also verifying the quality gates, usually it will take 10-15 working days for merging the code but if the overall load is less it might be earlier than that. Any additional information needed will be asked by maintainers like test case results, static reports and so on.

## Step7: Releasing version
If all the features of libraries are completed with stable code and well documented code. Maintainer team will publish the code in MavenCentral and would ask the contributor to verify and update the Readme for updating the usage for the library.

## Step8: What Next
There are multiple ways to challenge yourself in this community, you can continue contributing for more libraries and develop more features.
Once maintainer team recognize your contribution and nominate you for Maintainer role in the community and further you can be part of the technical panel for the respective platforms. 

