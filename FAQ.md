## Error while installing Dev Eco Studio SDK: Getting "Network connection Failed. Check the network or Proxy setting."

Solution 1: To solve this temporarily you can cancel the setup and While start the set up select ***China*** as Region instead of India.

Solution 2: Try changing the SDK location from C:\Users\{username}\AppData\Local\Huawei\Sdk to something else.


## Getting error "Failure[INSTALL_PARSE_FAILED_USESDK_ERROR]" while running the emulator.
Reason: The target or releaseType field in the config.json file does not match the device. 

Solution: Navigate to Project. Go to entry >> src >> main. Open config.json
1. Remove `releaseType` label and value tag under `apiVersion` attribute.
2. Change `releaseType` value to `release` instead of `beta1`.

Clean and build the project. Now you should see the Emulator running :smiley:


