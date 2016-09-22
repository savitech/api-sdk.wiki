As mentioned in our [API Standards](https://github.com/savitech/api-sdk/wiki/Savi-API-Standards), Savi uses strict protocol response codes to allow clients to make simple decisions without parsing response messages. Below are our standard response codes for the HTTP protocol.

| Code | Meaning | Example That Would Trigger This |
|:----:|:---------|:---------------------------------|
| 200 | OK / SUCCESS | Any successful transaction |
| 202 | ACCEPTED | Any transaction that was accepted, is valid, but will be performed later |
| 204 | NO CONTENT | The request is valid but an answer is not possible due to the state of the resource |
| 401 | UNAUTHORIZED | Invalid apiKey or password |
| 402 | NO LONGER AUTHORIZED | Valid apiKey and password but account is no longer active |
| 403 | RESOURCE FORBIDDEN | Valid credentials but user does not have permissions to view/modify the resource |
| 404 | RESOURCE NOT FOUND | Requested resource is not found |
| 407 | PROXY AUTH FAILURE | User's credentials failed proxy authentication. Only used for SAML2-based users |
| 409 | RESOURCE CONFLICT | User is attempting to modify the resource to a state that is not allowed or no longer applicable
| 412 | PRECONDITIONS FAILED | User did not pass all required data fields
| 413 | REQUEST TOO LARGE | User attempted to pass message larger than the protocol will support |
| 415 | UNSUPPORTED SERIALIZATION  | User did not pass data in required format (see _Note_ below) |
| 416 | UNSUPPORTED RANGE | User passed correct attributes but they do not fall in range of values supported |
| 503 | SERVICE UNAVAILABLE | The invoked service is temporarily unavailable |
| 504 | DEPENDENCY UNAVAILABLE | The invoke service is dependent on an external service that is unavailable |

## Instructions
Clients should:
* Assume anything with a `2xx` series response is a success
* Not re-attempt any failure with a `4xx` series response. Re-attempts will still fail.
* Re-attempt anything with a `5xx` series response (at least up to `N` times). These are temporary errors.

## Notes
### Security
Savi HTTP-based API endpoints will only accept data sent on `port:443` (i.e., the HTTPS default port) to ensure customers do not inadvertantly send us unencrypted data.

### Supported File Sizes
Clients can POST messages up to 128 MB is size. Larger data transfer should use [FTPS](https://github.com/savitech/api-sdk/wiki/FTP-Response-Codes).

### 415 Response Code
As outlined in our [API Standards](https://github.com/savitech/api-sdk/wiki/Savi-API-Standards) all functional APIs use JSON-based serialization and should be sent with `application/json` encoding in the HTTP context header. The exception are posts to Savi's _IoTA Adaptor_, which can accept any encoding format.

All Savi API gateways will check linting and provide a `415` response if the request has unexpected or incorrect encoding.