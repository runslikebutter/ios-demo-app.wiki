# Change Log

-----

### BMXCore
#### Version 2.0.0 (2021-06-25)

##### Add new APIs
* registerWebhook

register a new Webhook for a unit. If the URL for the Webhook is registered already, the API just uses the existed Webhook without registering a duplicated Webhook.

* unregisterWebhook

unreigster a Webhook by using a tennant Id and the Webhook Id.

##### Breaking changes

The APIs in the list below are removed from the SDK 2.0.0
* registerDevice
* updateDevice

The callback is removed from BMXCoreKit.shared.logoutUser

### BMXCall
#### Version 1.0.16 (2021-06-25)
fix: unregister pjsip account when logging out