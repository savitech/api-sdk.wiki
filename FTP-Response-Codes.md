>Special Note: Savi only uses FTP to ingest data. See _FTP Ingestion Instructions below_.

As mentioned in our [API Standards](https://github.com/savitech/api-sdk/wiki/Savi-API-Standards), Savi uses strict protocol response codes to allow clients to make simple decisions without parsing response messages. Below are our standard response codes for the FTP protocol.

| Code | Meaning | Example That Would Trigger This |
|:----:|:---------|:---------------------------------|
| 226 | OK / SUCCESS | Any successful transaction |
| 331 | UNAUTHORIZED | Invalid apiKey or password |
| 332 | NO LONGER AUTHORIZED | Valid apiKey and password but account is no longer active |
| 501 | UNSUPPORTED SERIALIZATION  | User did not pass data in required format (see _Note_ below) |
| 515 | SERVICE UNAVAILABLE | The invoked service is temporarily unavailable |
| 521 | DEPENDENCY UNAVAILABLE | The invoke service is dependent on an external service that is unavailable |
| 525 | ACCEPTED | Any transaction that was accepted, is valid, but will be performed later |
| 552 | REQUEST TOO LARGE | User attempted to pass message larger than the protocol will support |

## Instructions
#### FTP-based Ingestion
FTP ingestion at Savi is via a fire-walled gateway. We do this via use of FTPS (i.e., _**Implicit FTP over TLS with Passive Transfer Mode**_). This enables us to provide a secured session with one-directional, immutable data transfer. Please contact help@savi.com if you need assistance or if your FTP client requires local storage of our SSL certificates. 

#### Processing Based on Response Code
Clients should:
* Assume anything with a `266` or `525` response is a success
* Not re-attempt any failure with a `3xx` series or `552` response. Re-attempts will still fail.
* Re-attempt anything with a `515` or `521` response (at least up to `N` times). These are temporary errors.