## Richardson Maturity Level 2+
All of our APIs are true [REST](https://en.wikipedia.org/wiki/Representational_state_transfer) APIs. At Savi, we follow the [Richardson Maturity Model](http://martinfowler.com/articles/richardsonMaturityModel.html). All APIs have a minimum Maturity Level of 2 and a target Maturity Level of 3.

_See [help](https://github.com/savitech/api-sdk/wiki/Help-On-REST-Verb-Use) on use of nouns and verbs for REST APIs if needed_

## Security
Wherever allowed by the protocol, Savi employs [TLS 1.2](https://en.wikipedia.org/wiki/Transport_Layer_Security) to establish secure, encrypted sessions with bi-directional confirmability of SSL certificates.

## Authentication
All of our APIs use API keys and passwords for authentication. How these are sent will depend on protocol used. In general use the apiKey as `username` and password as `password`. See distinct protocols for additional details

## Serialization
All of our functional APIs use JSON serialization for all request and response data. Functional API requests should be sent with content encoding (a.k.a. content type) of `application/json`.

The only exception is Savi' _Internet of Things Adapter_ ("IoTA"). Savi's IoTA can accept any input serialization (see [_API-less Ingestion_](https://github.com/savitech/api-sdk/wiki/API-less-Ingestion) for more information). Its response is based on the input protocol. See Savi's Product Management for additional details on Savi's IoTA.

## Response Codes
Savi uses strict protocol response codes to allow clients to make simple decisions without parsing response messages (e.g. never re-attempt an `HTTP` `POST` if receiving a `4xx` response code). See our page on [HTTP] (https://github.com/savitech/api-sdk/wiki/HTTP-Response-Codes) for response codes applicable to REST APIs.

Note: Savi supports many protocols. See the respective page for response codes by protocol:
* [HTTP](https://github.com/savitech/api-sdk/wiki/HTTP-Response-Codes)
* [FTP](https://github.com/savitech/api-sdk/wiki/FTP-Response-Codes)
* [GPRS](https://github.com/savitech/api-sdk/wiki/GPRS-Ingestion-and-Response)

## SLAs
#### Uptime
99.95%

#### Responsiveness
Unless otherwise documented, all APIs adhere to the following response time SLAs (0.95p):

| Response Type | Examples | Timeout Threshold |
|:--------------|----------|------------------:|
| Single Discrete Entity | Calls to systems contained entirely with Savi | 5 seconds |
| Single Chained Entity | Calls that require calls to external systems (e.g., weather, Google Directions) | 10 seconds |
| Cross-Entity | Calls that traverse multiple entities and bring back large data sets of results | 15 seconds |

#### Supported Client Time Outs

| Metric | Value |
|:--------|------:|
| Connectivity Timeout | 2 seconds |
| Response Timeout | 20 seconds |

## Developer Documentation
Savi uses the [Open API Specification](https://github.com/OAI/OpenAPI-Specification) via _Swagger_ to provide live documentation of our APIs. See our _[API Docs](https://github.com/savitech/api-sdk/wiki/API-Docs)_ page for details.