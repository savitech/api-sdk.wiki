Interfacing with Savi can be divided several different mechanisms with the main two being: 
1.  Asynchronous data to our standard endpoints aka our Internet of Things Adapter (IOTA)
2.  Web Application REST interface sometimes referred to as NEAT

## Security
Wherever allowed by the protocol, Savi employs [TLS 1.2](https://en.wikipedia.org/wiki/Transport_Layer_Security) to establish secure, encrypted sessions with bi-directional confirmability of SSL certificates.

## Authentication
Authentication is required on all of our endpoints.  Asynchronous data to our static endpoints (IOTA) we address as publisher keys or pub keys where as our Web Application APIs use API keys.  In general these are both synonymous with `username` and we always require a password.  How these are sent will depend on protocol used.  See distinct protocols for additional details.

## Content Types
JSON is the standard for our endpoints so where applicable messages should be sent with content encoding (a.k.a. content type) of `application/json`.

Data coming to Savi's IoTA endpoints is still preferred as JSON but is created to accept any input serialization to help ease the development burden on others.  See [_API-less Ingestion_](https://github.com/savitech/api-sdk/wiki/API-less-Ingestion) for more information. 

## Response Codes
Savi uses protocol response codes to allow clients to make simple decisions without having to parse response messages (e.g. never re-attempt an `HTTP` `POST` if receiving a `4xx` response code). See our page on [HTTP](https://github.com/savitech/api-sdk/wiki/HTTP-Response-Codes) for response codes applicable to REST APIs.

Note: Savi supports many protocols. See the respective page for response codes by protocol:
* [HTTP](https://github.com/savitech/api-sdk/wiki/HTTP-Response-Codes)
* [FTP](https://github.com/savitech/api-sdk/wiki/FTP-Response-Codes)
* [GPRS](https://github.com/savitech/api-sdk/wiki/GPRS-Ingestion-and-Response)

## Richardson Maturity Level 2+
We aim for our APIs to be true [REST](https://en.wikipedia.org/wiki/Representational_state_transfer) APIs.  We follow the [Richardson Maturity Model](http://martinfowler.com/articles/richardsonMaturityModel.html) and target level 3

_See [help](https://github.com/savitech/api-sdk/wiki/Help-On-REST-Verb-Use) on use of nouns and verbs for REST APIs if needed_

#### Responsiveness and Availabilty
All of our systems are high availability and developed for no downtime beyond very rare large scheduled maintenance efforts.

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
Savi uses the [Open API Specification](https://github.com/OAI/OpenAPI-Specification) via _Swagger_ to provide live documentation of our APIs. 