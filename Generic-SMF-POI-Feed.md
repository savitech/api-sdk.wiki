## Background
This feed defines how customers can provide batch data in point of interest locations (a.k.a., POIs) used in Savi's geoinference-based analytics

## Formats Supported
Data providers can send poi-definitions data in any of three formats:
* JSON
* XML
* CSV

Note: The CSV must include a header row to enable us to guard against ordering issues.

## Contents
Each poi-definition will include the following elements. 

### POI Identity Information
Savi converts all names, aliases and reference ID to UPPER CASE as a UX standardization convention.

| Field          | Description | Required? | Type | Example |
|:---------------|-------------|:---------:|:-----:|--------------------|
| `referenceId` | Customer's internal reference ID for the POI | **Mandatory** | `String` | `"PB675SB"` | 
| `name` | POI name as used by the customer | **Mandatory** | `String` | `"Northeast Distribution Center"` | 
| `alias` | Customer' internal or preferred alias for the POI reference ID. This is only applicable for some customer | Optional | `String` | `"P675"` | 

### POI Location Information
Without location, Savi can not perform any geoinference-based analytics. Senders *must* either provide either of following in order for Savi to determine the POI's location:

* A latitude, longitude pair (either `DecimalDegrees` pair or `DDMMSS` pair) OR
* Full address (street, city, state at a minimum)

Senders can provide both (latitude-longitude and address). If senders provide both, Savi will honor the provided latitude-longitude pair. If senders, provide only address information, Savi will geocode this using best public data available.

| Field          | Description | Required? | Type | Example |
|:---------------|-------------|---------|:-----:|--------------------|
|`latitudeDecimalDegrees`|Latitude of location in decimal degrees.| *See Note above*|`Decimal`| `38.80436`|
|`longitudeDecimalDegrees`|Latitude of location in decimal degrees.| *See Note above*|`Decimal`| `-74.044636`|
|`latitudeDDMMSS`|Latitude of location in `DDMMSS` format.| *See Note above*|`Decimal`| `384816`|
|`longitudeDDMMSS`|Latitude of location in `DDMMSS` format.| *See Note above*|`Decimal`| `-770532`|
| `addressStreet` |Address: Street Name and Unit Number|*See Note above*|`String`|`"3601 Eisenhower Avenue"`|
| `addressCity` |Address: City Name|*See Note above*|`String`|`"Alexandria"`|
| `addressState` |Address: State or Province Name (or abbreviation)|*See Note above*|`String`|`"CA"`|
| `addressPostalCode` |Address: Postal Code| Optional |`String`|`"22304"`|
| `addressCountryCode` |Address: Country Code in ISO 3160 two-letter country code| Optional |`String`|`"US"`|
| `addressCountryName` |Address: Country name| Optional |`String`|`"United States"`|



| <ul><li>Shipment ID to Shipper</li><li>Shipment ID to Plan and POIs</li><li>Optional Vessel and Carrier IDs</li></ul> | Generic SMF Shipment SCM Feed |