 
At first we need to complete the setup of the HarmonyOS IDE (i.e. **DevEco Studio**), which can be carried out by referring to the following steps:

### 1. Registering for HUAWEI Developer Account: [[Documentation](https://developer.huawei.com/consumer/en/doc/start/registration-and-verification-0000001053628148)]
Before starting with the DevEco, please [register](https://id5.cloud.huawei.com/CAS/portal/userRegister/regbyemail.html) for Huawei ID and get it verified as it is mandatory to access the remote simulator.
While register you need to provide bank details and ID proof for [identity verification](https://developer.huawei.com/consumer/en/doc/start/ibca-0000001062388135).
> * Name on ID proof and Bank document must be same.<br>
> * Age limit is 16 years old and over to create an account.

**Note:** 1 or 2 working days will take for account verification and if not complete within 2 days, please raise a [ticket](https://developer.huawei.com/consumer/en/support/feedback/#/ticketlist) for your issue. 

### 2. Downloading & Installing IDE: [[Documentation](https://developer.harmonyos.com/en/docs/documentation/doc-guides/environment_config-0000001052902427)]
* Download [DevEco Studio 3.0 Beta2 Software](https://developer.harmonyos.com/cn/develop/deveco-studio#download_beta).
* Set up the DevEco Studio development environment. The DevEco Studio development environment depends on the network environment. You need to connect to the network to ensure the normal use of the tool. 
* After installation, configure the development environment according to the following two situations:
    1. If you can directly access the Internet, you only need to download the [HarmonyOS SDK](https://developer.harmonyos.com/en/docs/documentation/doc-guides/environment_config-0000001052902427) .
    2. If the network cannot directly access the Internet, it needs to be accessed through a [proxy server](https://developer.harmonyos.com/en/docs/documentation/doc-guides/environment_config-0000001052902427#section11105193853519).
> * If having any issue while downloading **HarmonyOS Legacy SDK**, please refer: [https://stackoverflow.com/questions/71494370/devecostudio-no-sdk-file-downloaded-on-installing-devecostudio](https://stackoverflow.com/questions/71494370/devecostudio-no-sdk-file-downloaded-on-installing-devecostudio)
> * **SDK(API version-7)** needs to be installed in both **OpenHarmony SDK** and **HarmonyOS Legacy SDK**.
* Developers can refer to the following link to complete the relevant configuration of device debugging:
    1. [Use real device for debugging](https://developer.harmonyos.com/en/docs/documentation/doc-guides/ide_debug_device-0000001053822404)
    2. [Use the simulator for debugging](https://developer.harmonyos.com/en/docs/documentation/doc-guides/ide_debug_emulator-0000001115721921)