As mentioned in our [API Standards](https://github.com/savitech/api-sdk/wiki/Savi-API-Standards), Savi uses strict protocol response codes to allow clients to make simple decisions without parsing response messages. Below are our standard response codes for the HTTP protocol.

| Code | Meaning | Example That Would Trigger This |
|:----:|:---------|:---------------------------------|
| 200 | OK / SUCCESS | Any successful transaction |
| 202 | ACCEPTED | Any transaction that was accepted, is valid, but will be performed later |
| 401 | UNAUTHORIZED | Invalid apiKey or password |
| 402 | NO LONGER AUTHORIZED | Valid apiKey and password but account is no longer active |
| 403 | RESOURCE FORBIDDEN | Valid credentials but user does not have permissions to view/modify the resource |
| 404 | RESOURCE NOT FOUND | Request resource is not found |
| 409 | RESOURCE CONFLICT | User is attempting to modify the resource to a state that is not allowed or no longer applicable
| 412 | PRECONDITIONS FAILED | User did not pass all required data fields
| 415 | UNSUPPORTED SERIALIZATION  | User did not pass data in required format (see _Note_ below) |
| 416 | UNSUPPORTED RANGE | User passed correct attributes but they do not fall in range of values supported |
| 503 | SERVICE UNAVAILABLE | The invoked service is temporarily unavailable |
| 504 | DEPENDENCY UNAVAILABLE | The invoke service is dependent on an external service that is unavailable |

Note: tODO