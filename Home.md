#Welcome to IBM Bluemix Mobile Services

With IBM® Bluemix® Mobile Services, you can incorporate pre-built, managed, and scalable cloud services into your mobile applications without relying on IT involvement. You can focus on building your mobile apps instead of the complexities of managing the back-end infrastructure. Each of the mobile services can be used independently. You can also use them together to get the most benefit. 

Below list outline each of the Bluemix Services you can find open sourced SDKs for in this Github organization and associated repositories.

## Content
* [Getting Started with Bluemix Mobile Services](#getting-started-with-bluemix-mobile-services)
* [IBM Mobile Client Access](#ibm-mobile-client-access)
* [IBM Push Notifications](#ibm-push-notifications)
* [IBM Mobile Analytics](#ibm-mobile-analytics)
* [IBM Object Storage](#ibm-object-storage)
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
	* Swift SDK [bluemix-pushnotifications-swift-sdk](https://github.com/ibm-bluemix-mobile-services/bluemix-pushnotifications-swift-sdk)

## IBM Mobile Analytics
[link](https://github.com/ibm-bluemix-mobile-services/mfp-clientsdk-android-analyticsspec)
[link](https://github.com/ibm-bluemix-mobile-services/bms-clientsdk-android-analytics)
[link](https://github.com/ibm-bluemix-mobile-services/bms-clientsdk-swift-analytics)
[link](https://github.com/ibm-bluemix-mobile-services/bms-clientsdk-swift-analytics-api)

## IBM Object Storage
[link](https://github.com/ibm-bluemix-mobile-services/bluemix-objectstorage-swift-sdk)

## Advanced samples
[link](https://github.com/ibm-bluemix-mobile-services/bms-samples-hellotodo-advanced)

## Miscellaneous
[link](https://github.com/ibm-bluemix-mobile-services/bluemix-simple-http-client-swift)
[link](https://github.com/ibm-bluemix-mobile-services/bluemix-simple-logger-swift)
[link](https://github.com/ibm-bluemix-mobile-services/bluemix-generator)
[link](https://github.com/ibm-bluemix-mobile-services/appbuilder-storecatalog-backend)
[link](https://github.com/ibm-bluemix-mobile-services/swiftenv-docker)
[link](https://github.com/ibm-bluemix-mobile-services/appbuilder-storecatalog-client)

## Discontinued components
[link](https://github.com/ibm-bluemix-mobile-services/bms-samples-ios-bluelist)
[link](https://github.com/ibm-bluemix-mobile-services/bms-samples-android-bluelist)
[link](https://github.com/ibm-bluemix-mobile-services/bms-clientsdk-android-ssoauthmanager)
[link](https://github.com/ibm-bluemix-mobile-services/bms-clientsdk-swift-ssoauthmanager)
[link](https://github.com/ibm-bluemix-mobile-services/bms-monitoring-sdk-node)

## JSONStore
[link](https://github.com/ibm-bluemix-mobile-services/jsonstore-ios)
[link](https://github.com/ibm-bluemix-mobile-services/jsonstore-android)
[link](https://github.com/ibm-bluemix-mobile-services/jsonstore-javascript)
[link](https://github.com/ibm-bluemix-mobile-services/jsonstore-cordova)



