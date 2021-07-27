## Library Analysis

Before proceeding with library development, we need to check for the value addition of the library by verifying few important points:
1)	Deprecated libraries and the libraries that are not maintained currently need not be taken for development. These details can be found in the readme section of the library.
![](https://github.com/applibgroup/applibgroup/blob/main/image_resources/Analysis_1.PNG)

2)	License: Ensure that the licensing used by the library is not private, it should be open sourced and free to use. License information is attached along with the project in License.txt file.
![](https://github.com/applibgroup/applibgroup/blob/main/image_resources/Analysis_2.PNG)
3)	The library should be purely written in Java. This detail can be found in the Languages section of the project
![](https://github.com/applibgroup/applibgroup/blob/main/image_resources/Analysis_3.PNG)
4)	If the android project includes only sample application, we need to check if it is feasible to separate the project into library and sample application. For example, library and sample application can be separated as different modules in the below project.
https://github.com/hongyangAndroid/MixtureTextView

5)	Check the third party dependencies from library build.gradle. If there are multiple dependencies that are not already present in harmony, we can reserve this library for later. If dependent libs are already developed, we can continue to check Step 5, else if there are very few dependencies, we can check how much effort is required to develop these based on the android dependencies it has.
![](https://github.com/applibgroup/applibgroup/blob/main/image_resources/Analysis_4.PNG)
6)	If the android project includes only library and no sample application, then we need to estimate the effort required to develop the sample app.
7)	Identify the core features that are part of the library and the main APIs on which they are dependent. We need to check if there are similar APIs in OHOS to achieve the same. If similar features are already developed as part of any other library in OHOS, then it is better not to select this library for development.
8)	If there are any APIs for which we don’t have any corresponding API in OHOS check for alternative ways to implement the same functionality or if the same can be developed from scratch.
9)	In case of any additional features that cannot be developed due to missing APIs, then these can be marked as limitation in readme and could be developed in future releases.
