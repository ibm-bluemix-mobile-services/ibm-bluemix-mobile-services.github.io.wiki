#Welcome to IBM Bluemix Mobile Services

With IBM® Bluemix® Mobile Services, you can incorporate pre-built, managed, and scalable cloud services into your mobile applications without relying on IT involvement. You can focus on building your mobile apps instead of the complexities of managing the back-end infrastructure. Each of the mobile services can be used independently. You can also use them together to get the most benefit. 

Below list outline each of the Bluemix Services you can find open sourced SDKs for in this Github organization and associated repositories.

## Content
* [Getting Started with Bluemix Mobile Services](#getting-started-with-bluemix-mobile-services)
* [IBM Mobile Client Access](#ibm-mobile-client-access)
* [IBM Push Notifications](#ibm-push-notifications)
* [IBM Mobile Analytics](#ibm-mobile-analytics)
* [IBM Object Storage](#ibm-object-storage)
* [Mobile App Builder](#mobile-app-builder)
* [Advanced samples](#advanced-samples)
* [Miscellaneous](#miscellaneous)
* [Discontinued components](#discontinued-components)
* [JSONStore](#jsonstore)

## Getting Started with Bluemix Mobile Services

[Read Bluemix documentation](https://console.ng.bluemix.net/docs/mobile/index.html#mobile)

* HelloTodo backend application created when using the MobileFirst Services Starter
	* [bms-hello-todo-strongloop](https://github.com/ibm-bluemix-mobile-services/bms-hellotodo-strongloop)

* HelloWorld mobile application samples - simple applications that ping Bluemix backend created when using MobileFirst Services Starter and ensure you've configured your client sdk correctly. 
	* Swift sample [bms-samples-swift-hellobluemix](https://github.com/ibm-bluemix-mobile-services/bms-samples-swift-hellobluemix)
	* Objective-C sample [bms-samples-ios-helloworld](https://github.com/ibm-bluemix-mobile-services/bms-samples-ios-helloworld)
	* Android sample [bms-samples-android-helloworld](https://github.com/ibm-bluemix-mobile-services/bms-samples-android-helloworld)
	* Objective-C sample [bms-samples-cordova-helloworld](https://github.com/ibm-bluemix-mobile-services/bms-samples-cordova-helloworld)

* HelloTodo mobile application samples - a bit more sophisticated applications that are demonstrating how to leverage full functionality of HelloTodo backend created previously
	* Swift sample [bms-samples-swift-hellotodo](https://github.com/ibm-bluemix-mobile-services/bms-samples-swift-hellotodo)
	* Objective-C sample [bms-samples-ios-hellotodo](https://github.com/ibm-bluemix-mobile-services/bms-samples-ios-hellotodo)
	* Android sample [bms-samples-android-hellotodo](https://github.com/ibm-bluemix-mobile-services/bms-samples-android-hellotodo)
	* Cordova sample [bms-samples-cordova-hellotodo](https://github.com/ibm-bluemix-mobile-services/bms-samples-cordova-hellotodo)

* Core Bluemix Client SDK. Responsible for pluggable HTTP, security and analytics layers
	* Swift BMSCore [bms-clientsdk-swift-core](https://github.com/ibm-bluemix-mobile-services/bms-clientsdk-swift-core)
	* Objective-C IMFCore, not open sourced, to be discontinued in favor of Swift SDK in future [IMFCore Cocoapod](https://cocoapods.org/pods/IMFCore)
	* Android BMSCore [bms-clientsdk-android-core](https://github.com/ibm-bluemix-mobile-services/bms-clientsdk-android-core)
	* Cordova BMSCore [bms-clientsdk-cordova-plugin-core](https://github.com/ibm-bluemix-mobile-services/bms-clientsdk-cordova-plugin-core)

* MobileFirst Services Started boilerplate. For internal use.
	* [bms-boilerplate](https://github.com/ibm-bluemix-mobile-services/bms-boilerplate)

## IBM Mobile Client Access

Use the IBM® Mobile Client Access for Bluemix® service to protect Node.js, Java for Liberty and Swift servers. By instrumenting your server/mobile app with the Mobile Client Access SDK, you can require users to log in to access to requested resources. 

[Read Bluemix documentation](https://console.ng.bluemix.net/docs/services/mobileaccess/index.html)

* HelloAuthentication sample demonstrate a simple case of using the Mobile Client Access to protect a Bluemix hosted backend application and access it from a mobile application
	* Swift sample [bms-samples-swift-helloauthentication](https://github.com/ibm-bluemix-mobile-services/bms-samples-swift-helloauthentication)
	* Objective-C sample [bms-samples-ios-helloauthentication](https://github.com/ibm-bluemix-mobile-services/bms-samples-ios-helloauthentication)
	* Android sample [bms-samples-android-helloauthentication](https://github.com/ibm-bluemix-mobile-services/bms-samples-android-helloauthentication)
	* Cordova sample [bms-samples-cordova-helloauthentication](https://github.com/ibm-bluemix-mobile-services/bms-samples-cordova-helloauthentication)

* Protect your backend/server application with Mobile Client Access authorization filters
	* PassportJS strategy for Node.js servers [bms-mca-token-validation-strategy](https://github.com/ibm-bluemix-mobile-services/bms-mca-token-validation-strategy)
	* Server side Swift SDK that can be used for protecting any Swift server [bms-mca-serversdk-swift](https://github.com/ibm-bluemix-mobile-services/bms-mca-serversdk-swift)
	* Kitura credentials plugin for Swift servers [bms-mca-kitura-credentials-plugin](https://github.com/ibm-bluemix-mobile-services/bms-mca-kitura-credentials-plugin)
	* TAI for Liberty servers (not opens sourced yet) [TAI.zip](https://imf-tai.ng.bluemix.net/public/TAI.zip)
	
* Create custom identity providers in addition to the social identity providers available out of the box
	* Simple custom identity provider with hardcoded user repository [bms-mca-custom-identity-provider-sample](https://github.com/ibm-bluemix-mobile-services/bms-mca-custom-identity-provider-sample)
	* Advanced custom identity provider with user management console [bms-mca-custom-identity-provider-with-user-management](https://github.com/ibm-bluemix-mobile-services/bms-mca-custom-identity-provider-with-user-management)

* The Client side SDK used to instrument mobile applications for the Mobile Client Access service
	* Swift BMSSecurity [bms-clientsdk-swift-security](https://github.com/ibm-bluemix-mobile-services/bms-clientsdk-swift-security)
	* Swift BMSSecurity add-on for Facebook authentication [bms-clientsdk-swift-security-facebookauthentication](https://github.com/ibm-bluemix-mobile-services/bms-clientsdk-swift-security-facebookauthentication)
	* Swift BMSSecurity add-on for Google authentication [bms-clientsdk-swift-security-googleauthentication](https://github.com/ibm-bluemix-mobile-services/bms-clientsdk-swift-security-googleauthentication)
	* Objective-C IMFFacebookAuthentication, not open sourced, to be discontinued in favor of Swift SDK in future [IMFFacebookAuthentication Cocoapod](https://cocoapods.org/pods/IMFFacebookAuthentication)
	* Objective-C IMFGoogleAuthentication, not open sourced, to be discontinued in favor of Swift SDK in future [IMFGoogleAuthentication Cocoapod](https://cocoapods.org/pods/IMFGoogleAuthentication)
	> Android applications do not require a separate BMSSecurity SDK. All the required components are bundled with the BMSCore SDK. 
	* Android BMSSecurity add-on for Facebook authentication [bms-clientsdk-android-security-facebookauthentication](https://github.com/ibm-bluemix-mobile-services/bms-clientsdk-android-security-facebookauthentication)
	* Android BMSSecurity add-on for Google authentication [bms-clientsdk-android-security-googleauthentication](https://github.com/ibm-bluemix-mobile-services/bms-clientsdk-android-security-googleauthentication)
	> Cordova applications do not require a separate plugin for using Mobile Client Access. All the required components are bundled with the Core plugin

* A server side SDK used to obtain accessToken from the Mobile Client Access service via client_credentials flow
	* Node.JS server side SDK [bms-mca-oauth-sdk](https://github.com/ibm-bluemix-mobile-services/bms-mca-oauth-sdk)

## IBM Push Notifications
The IBM® Push Notifications for Bluemix® service provides a unified platform to send and manage mobile push notifications that are targeted to iOS and Android platforms. This service manages the mapping of your application users to their devices, device platform, and handles dispatching push notifications to the devices. With this service, you can send broadcasts, unicasts (based on userID, deviceID), and tags (or topics) based on push notifications to your mobile application users.

[Read Bluemix documentation](https://console.ng.bluemix.net/docs/services/mobilepush/index.html)

* HelloPush sample demonstrate a simple case of using the IBM Push Notifications service to send and receive notifications
	* Swift sample [bms-samples-swift-hellopush](https://github.com/ibm-bluemix-mobile-services/bms-samples-swift-hellopush)
	* Objective-C sample [bms-samples-ios-hellopush](https://github.com/ibm-bluemix-mobile-services/bms-samples-ios-hellopush)
	* Android sample - [bms-samples-android](https://github.com/ibm-bluemix-mobile-services/bms-samples-android-hellopush)
	* Cordova sample - [bms-samples-cordova-hellopush](https://github.com/ibm-bluemix-mobile-services/bms-samples-cordova-hellopush)

* Client side SDK is used to instrument mobile applications for the IBM Push Notifications service in order to register and receive notifications
	* Swift BMSPush [bms-clientsdk-swift-push](https://github.com/ibm-bluemix-mobile-services/bms-clientsdk-swift-push)
	* Objective-C IMFPush, not open sourced, to be discontinued in favor of Swift SDK in future [IMFPush Cocoapod](https://cocoapods.org/pods/IMFPush)
	* Android BMSPush [bms-clientsdk-android-push](https://github.com/ibm-bluemix-mobile-services/bms-clientsdk-android-push)
	* Cordova BMSPush [bms-clientsdk-cordova-plugin-push](https://github.com/ibm-bluemix-mobile-services/bms-clientsdk-cordova-plugin-push)

* Server side SDK is used to send push notifications
	* Swift SDK [bms-pushnotifications-serversdk-swift](https://github.com/ibm-bluemix-mobile-services/bms-pushnotifications-serversdk-swift)

## IBM Mobile Analytics
The IBM® Mobile Analytics for Bluemix® service provides key app usage and performance insights for mobile app developers and app owners. By using Mobile Analytics app owners and developers can understand what is happening on the "user side", and they can use this insight to build better apps that are hyper-relevant to users and that stand out in the veritable sea of mobile apps.

[Read Bluemix documentation](https://console.ng.bluemix.net/docs/services/mobileanalytics/index.html)

* Client side SDK is used to instrument mobile applications for the IBM Mobile Analytics service in order to collect and send logs and analytics data
	* Swift SDK [bms-clientsdk-swift-analytics](https://github.com/ibm-bluemix-mobile-services/bms-clientsdk-swift-analytics)
	* Android SDK [bms-clientsdk-android-analytics](https://github.com/ibm-bluemix-mobile-services/bms-clientsdk-android-analytics)

* Analytics API is an internal component bundled with BMSCore, there's no need to install it separately
	* [mfp-clientsdk-android-analyticsspec](https://github.com/ibm-bluemix-mobile-services/mfp-clientsdk-android-analyticsspec)
	* [bms-clientsdk-swift-analytics-api](https://github.com/ibm-bluemix-mobile-services/bms-clientsdk-swift-analytics-api)

## IBM Object Storage
IBM® Object Storage for Bluemix® provides you with access to a fully provisioned Swift Object Storage account to manage your data. Swift provides a fully distributed, API-accessible storage platform. You can use it directly in your applications or for backups, making it ideal for cost effective, scale-out storage.

[Read Bluemix documentation](https://console.ng.bluemix.net/docs/services/mobileanalytics/index.html)

* Server side SDK is used to communicate with Object Storage from Swift based servers
	* Swift SDK [bluemix-objectstorage-serversdk-swift](https://github.com/ibm-bluemix-mobile-services/bluemix-objectstorage-serversdk-swift)

* Client side SDK is used to communicate with Object Storage from iOS/OSX/WatchOS/tvOS apps
	* Swift SDK [bluemix-objectstorage-clientsdk-swift](https://github.com/ibm-bluemix-mobile-services/bluemix-objectstorage-clientsdk-swift)
	
## Mobile App Builder
* The Store Catalog Mobile Backend prepares a Bluemix backend using API Connect, Cloudant NoSQL DB, and Object Storage services on Bluemix [appbuilder-storecatalog-backend](https://github.com/ibm-bluemix-mobile-services/appbuilder-storecatalog-backend)

## Advanced samples

This helloTodoAdvanced sample app contains an Objective-C project, an Android project, a Cordova project, and a Node.js application that communicates with a StrongLoop-based mobile backend created with the MobileFirst™ Services Starter Boilerplate on IBM® Bluemix®. The sample extends the helloTodo application to include:

Authentication with the IBM Mobile Client Access for Bluemix service and Facebook identity provider.
Node.js modification to securely send push notifications with the IBM Push Notifications for Bluemix service.

* [bms-samples-hellotodo-advanced](https://github.com/ibm-bluemix-mobile-services/bms-samples-hellotodo-advanced)

## Miscellaneous
* Simple logger framework to use in server side Swift SDKs [bluemix-simple-logger-swift](https://github.com/ibm-bluemix-mobile-services/bluemix-simple-logger-swift)
* A networking abstraction layer on top of Kitura-Net framework to be used in server side Swift SDKs [bluemix-simple-http-client-swift](https://github.com/ibm-bluemix-mobile-services/bluemix-simple-http-client-swift)
* Docker images for various Swift versions on Linux [swiftenv-docker](https://github.com/ibm-bluemix-mobile-services/swiftenv-docker)
* Useful tool for scaffolding sample backend infrastructure [bluemix-generator](https://github.com/ibm-bluemix-mobile-services/bluemix-generator)

## Discontinued components
* [bms-samples-ios-bluelist](https://github.com/ibm-bluemix-mobile-services/bms-samples-ios-bluelist)
* [bms-samples-android-bluelist](https://github.com/ibm-bluemix-mobile-services/bms-samples-android-bluelist)
* [bms-clientsdk-android-ssoauthmanager](https://github.com/ibm-bluemix-mobile-services/bms-clientsdk-android-ssoauthmanager)
* [bms-clientsdk-swift-ssoauthmanager](https://github.com/ibm-bluemix-mobile-services/bms-clientsdk-swift-ssoauthmanager)
* [bms-monitoring-sdk-node](https://github.com/ibm-bluemix-mobile-services/bms-monitoring-sdk-node)

## JSONStore
* [jsonstore-ios](https://github.com/ibm-bluemix-mobile-services/jsonstore-ios)
* [jsonstore-android](https://github.com/ibm-bluemix-mobile-services/jsonstore-android)
* [jsonstore-javascript](https://github.com/ibm-bluemix-mobile-services/jsonstore-javascript)
* [jsonstore-cordova](https://github.com/ibm-bluemix-mobile-services/jsonstore-cordova)



