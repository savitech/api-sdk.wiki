## API-less Concept
Savi uses an "API-less" approach to ingestion of data. Simply send data, in any content encoding type, in any format to our _Internet Of Things Adaptor_ (IoTA) endpoint server farm, and we will ingest the data. All that you need is a valid URL, *publication key* (a.k.a. pubKey), and password. You can then send whatever data you wish to our endpoint farm, using one of our supported protocols:

| Protocol | URL | Authentication Instructions |
|:--------:|:----|:---------------------------------|
| [HTTPS](https://github.com/savitech/api-sdk/wiki/HTTP-Response-Codes) | `https://iota-https.savi.io` | In HTTP header, send `username=pubKey`, `password=password` |
| [FTPS](https://github.com/savitech/api-sdk/wiki/FTP-Response-Codes) | `ftps://iota-ftps.savi.io` | `Logon ID = pubKey`, `Logon Password = password` |
| [GPRS](https://github.com/savitech/api-sdk/wiki/GPRS-Ingestion-and-Response) | `tcp://iota-gprs.savi.io:xxxx` | Contact Savi Support for sensor-specific details |

_See our [REST API Standards](https://github.com/savitech/api-sdk/wiki/Savi-API-Standards) and respective protocols for response codes and additional instructions._ 

API-less ingestion allows Savi to ingest data it is not ready to process (using this data later for mapping, analytics, testing, etc.). It also allows Savi to integrate with customers who do not have the resources to modify their data to fit a vendor-specific API.

> Note: There is no _Swagger_ interface for this as: 1) There is no API and 2) We support ingestion using more than just HTTP.

## Out-of-the-Box Canonical Formats
Savi has defined some out-of-the-box canonical data formats, based on our *Sensor Message Format* (a.k.a. *Sensor Message Universal Read Format*, or *"SMURF"*) that will trigger a broad range of downstream analytics along our Sensor Analytic Graph. Customers who are able to send data in this format will be able to use many Savi features and analytics immediately, out-of-the-box. See the respective pages for details:

* [Shipment Triangle Overview](https://github.com/savitech/api-sdk/wiki/Shipment-Triangle-Overview)
* [Generic SMF POI Feed](https://github.com/savitech/api-sdk/wiki/Generic-SMF-POI-Feed) (and [Generic SMF Reference Alias Feed](https://github.com/savitech/api-sdk/wiki/Generic-SMF-POI-Reference-Alias-Feed))
* [Generic SMF Shipment SCM Feed](https://github.com/savitech/api-sdk/wiki/Generic-SMF-Shipment-SCM-Feed)
* [Generic SMF Telematics Feed](https://github.com/savitech/api-sdk/wiki/Generic-SMF-Telematics-Feed)
