## Background
Some data providers cannot send commercial standard ASC X12 or are not using cellular- (or satellite-) enabled sensors. To provide geoinference-based visibility services for them, we support ingestion using a simplified standard geolocation message (a.k.a. **gen-telematics**).

##Formats Supported
Data providers can send **gen-telematics** data in any of three formats:

* JSON
* XML
* CSV

Any CSV transfer must include a header row with column names matching the field name exactly to enable us to guard against ordering issues.

## Contents
Each **gen-telematics** message will include the following elements:

### Shipment Identity
Shipment ID is required (see [Shipment Feeds](https://github.com/savitech/api-sdk/wiki/Generic-SMF-Shipment-SCM-Feed)). Providing additional shipper and carrier data (including alternative reference IDs) enhances the analytics Savi can provide its customers:

