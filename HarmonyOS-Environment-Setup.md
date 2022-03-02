 
We first need to complete the setup of the HarmonyOS development environment, which can be carried out by referring to the following steps.

* Before starting the environment setup, please [register](https://id5.cloud.huawei.com/CAS/portal/userRegister/regbyemail.html) for Huawei ID and get it verified as it is mandatory to access the remote simulator. While register you need to provide bank details and ID proof for account verification. Also age limit is 16 years old and over to create an account.


   note : 1 or 2 working days will take for account verification and if not complete within 2 days please raise issue [ticket](https://developer.huawei.com/consumer/en/support/feedback/#/ticketlist)

* Download and install [DevEco Studio 3.0 Beta2 Software](https://developer.harmonyos.com/cn/develop/deveco-studio#download_beta).
* Set up the DevEco Studio development environment. Before downloading SDK make some changes in _**country.region.xml**_. (Path:- **C:\Users\YourUserName...\AppData\Roaming\Huawei\DevEcoStudio3.0\options**)
* In _country.region.xml_, change below property value to CN. (**countryregion name="CN"**)
* After making above changes, Go to **Settings -> SDK Manager -> HarmonyOS Legacy SDK**. Download SDK (**API version 7**)
* The DevEco Studio development environment depends on the network environment. You need to connect to the network to ensure the normal use of the tool. You can configure the development environment according to the following two situations:
    1. If you can directly access the Internet, you only need to [download the HarmonyOS SDK](https://developer.harmonyos.com/en/docs/documentation/doc-guides/environment_config-0000001052902427) .
    2. If the network cannot directly access the Internet, it needs to be accessed through a proxy server. Please refer to [Configuring the Development Environment ](https://developer.harmonyos.com/en/docs/documentation/doc-guides/environment_config-0000001052902427#section11105193853519).
* Developers can refer to the following link to complete the relevant configuration of device debugging:
    1. [Use real device for debugging](https://developer.harmonyos.com/en/docs/documentation/doc-guides/ide_debug_device-0000001053822404)
    2. [Use the simulator for debugging](https://developer.harmonyos.com/en/docs/documentation/doc-guides/ide_debug_emulator-0000001115721921)




