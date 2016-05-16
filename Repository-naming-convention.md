
## Naming convention for repositories under Bluemix Mobile Services organization

Existing repositories, created prior to May 2017, should remain as is. New repositories should follow the below convention. 

Note that some of the naming components can be omitted if it makes sense to. For example there's no need to specify [service] when repo is not service-specific. Slack Anton Aleksandrov if you have any questions/comments/concerns. 

## Naming convention for BMS components (e.g. Push, MCA, Mobile Analytics etc)

`bms-[service]-[componenttype]-[language/OS]`

Examples:

* bms-mca-clientsdk-swift
* bms-mca-serversdk-nodejs
* bms-mca-kitura-credentials-plugin
* bms-mca-custom-identity-provider-sample
* bms-push-serversdk-swift
* bms-push-clientsdk-android

## Naming convention for other Bluemix components (e.g. ObjectStorage)

`bluemix-[service]-[componenttype]-[language/OS]`

Examples:

* bluemix-objectstorage-serversdk-swift
* bluemix-objectstorage-clientsdk-swift
* bluemix-generator
* bluemix-simple-http-client-swift
* bluemix-simple-logger-swift
