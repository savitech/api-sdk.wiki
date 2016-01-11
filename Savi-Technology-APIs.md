## Savi API Standards
All of our APIs are true [REST](https://en.wikipedia.org/wiki/Representational_state_transfer) APIs. At Savi, we follow the [Richardson Maturity Model](http://martinfowler.com/articles/richardsonMaturityModel.html). All APIs have a minimum Maturity Level of 2 and a target Maturity Level of 3.

     See more on use of nouns and verbs for REST APIs

## Serialization
All of our functional APIs use JSON serialization for all request and response data. The only exception is Savi' _Internet of Things Adapter_ ("IoTA"). Savi's IoTA can accept any input serialization. Its response is based on the input protocol.

    See _Savi IoTA Overview_ for details.

## Response Codes
Savi uses strict protocol response codes to allow clients to make simple decisions without parsing response messages (e.g. never re-attempt an `HTTP` `POST` if receiving a `4xx` response code). Savi supports many protocols. See the respective page for response codes by protocol:
* HTTP
* FTP
* GPRS

## SLAs
#### Uptime
99.95%

#### Responsiveness
Unless otherwise documented, all APIs adhere to the following response time SLAs (0.95p):
| Response Type | Examples | Timeout Threshold |
|:-------------:|----------|------------------:|
| **Single Discrete Entity** | Calls to systems contained with Savi | 5 seconds
| **Single Chained Entity** | Calls that require calls to external systems (e.g., weather, Google Directions) | 10 seconds
| **Cross-Entity** | Calls that traverse multiple entities and bring back large data sets of results | 15 seconds

#### Supported Client Time Outs
| Metric | Value |
|--------|------:|
| Connectivity Timeout | 2 seconds |
| Response Timeout | 20 seconds |

 