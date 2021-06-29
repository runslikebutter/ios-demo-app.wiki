# Change Log

-----

### 2.0.0 (2021-06-25)

#### Add new APIs
* registerWebhook

register a new Webhook for a unit. If the url for the Webhook is registered already, we don't register the duplicated Webhook.

* unregisterWebhook

unreigster a Webhook by using a tennant Id and the Webhook Id.

#### Breaking changes

The APIs in the list below are removed from the SDK 2.0.0
* registerDevice
* updateDevice
