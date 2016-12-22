## Background
This feed defines how customers can provide batch data in point of interest locations (a.k.a., POIs) used in Savi's geoinference-based analytics

## Formats Supported
Data providers can send **poi-definition** data in any of three formats:
* JSON
* XML
* CSV

_Note:_ The CSV must include a header row to enable us to guard against ordering issues.

## Contents
Each **poi-definition** will include the following elements. 

### POI Identity Information
_Note:_ Savi converts all reference names and IDs to UPPER CASE ASCII to confirm with global supply chain standards (e.g., X12, EDIFACT, UNLOCODE).

| Field          | Description | Required? | Type | Example |
|:---------------|-------------|:---------:|:-----:|--------------------|
| `referenceId` | Customer's internal reference ID for the POI | **Mandatory** | `String` | `"B625"` | 
| `referenceName` | POI name as used by the customer | **Mandatory** | `String` | `"Eastern Distribution Center"` | 

### POI Location Information
*Note:* Without location, Savi can not perform any geoinference-based analytics. Senders *must* either provide either of following in order for Savi to determine the POI's location:

* A latitude, longitude pair (either `DecimalDegrees` pair or `DDMMSS` pair) OR
* Full address (street, city, state at a minimum)

Senders can provide both (latitude-longitude and address). If senders provide both, Savi will honor the provided latitude-longitude pair. If senders, provide only address information, Savi will geocode this using best public data available.

| Field          | Description | Required? | Type | Example |
|:---------------|-------------|---------|:-----:|--------------------|
|`latitudeDecimalDegrees`|Latitude of location in decimal degrees format|*See Note above*|`Decimal`| `38.80436`|
|`longitudeDecimalDegrees`|Latitude of location in decimal degrees format|*See Note above*|`Decimal`| `-74.044636`|
|`latitudeDDMMSS`|Latitude of location in signed `DDMMSS` format|*See Note above*|`String`| `384816`|
|`longitudeDDMMSS`|Latitude of location in signed `DDMMSS` format|*See Note above*|`String`| `-770533`|
| `addressStreet` |Address: Street Name and Unit Number|*See Note above*|`String`|`"3601 Eisenhower Avenue"`|
| `addressCity` |Address: City Name|*See Note above*|`String`|`"Alexandria"`|
| `addressState` |Address: State or Province Name (or abbreviation)|*See Note above*|`String`|`"CA"`|
| `addressPostalCode` |Address: Postal Code| Optional |`String`|`"22304"`|
| `addressCountryCode` |Address: Country Code in ISO 3160 two-letter country code| Optional |`String`|`"US"`|
| `addressCountryName` |Address: Country name| Optional |`String`|`"United States"`|

*Additional Note:* Savi half-even rounds all coordinates for commercial GPS to four decimal places to avoid over-precision issues.

### Business Classification and Rules Information
Savi will use the following information to drive rules for geoinferencing, algorithm application, notifications and classifications. All fields are *Optional*. If customers do not provide this data, Savi will default based on the shipment mode and customer organization.

| Field          | Description | Type | Default if not provided |
|:---------------|-------------|:----:|--------------------|
|`poiGeofence`|*Only supported for JSON feeds.<br>Geofence for the location. Must be provided in GeoJSON format as a [`Polygon`](http://geojson.org/geojson-spec.html#id4) object.|GeoJSON `String`| Geofence built from `poiRadiusKm`|
|`poiRadiusKm`|Size of geofence to build around the POI, in kilometers|`Decimal`| Calculated from `poiGeofence` or defaults to `1.0` km|
|`poiType`|<div>Business classification of this location, as used by the customer organization. Savi options are:<br><ul><li>`"plant"` or `"P"`: Plant</li><li>`"distributionCenter"` or `"DC"`: Distribution Center</li><li>`"customerSite"` or `"C"`: Customer site</li></ul>In addition, Savi supports the following UNLOCODE functional use codes (named or numbered):<br><ul><li>`"port"` or `1`: Sea port</li><li>`"railTerminal"` or `2`: Rail Terminal</li><li>`"roadTerminal"` or `3`: Road Terminal/Inland Port</li><li>`"airport"` or `4`: Airport</li><li>`"postOffice"` or `5`: Post Office</li><li>`"border"` or `"B"`: Customs or Border Crossing</li></div>|`String`|`"shippingPoint"`|
|`businessDivision`|Lowest level business division used by the organization to manage this POI|`String`|`Null`<br>Required if customer uses division-level organization|
|`managingAffiliate`|Affiliate entity who manages this POI|`String`|Defaults to customer's organization entity code|
|`etaNoticeWindowMins`|<div>Number of minutes before schedule arrival at a ShippingPoint when Savi should begin generated ETA events for shipments traveling to this POI that are projected to be outside the ETA on-time window.<br><br>_Example:_ `360` means do not generate events until the shipment is within 6 hours of planned arrival</div>|`Integer`|Defaults to customer's global rules|
|`etaWarningMins`|<div>Number of minutes outside of planned arrival (to this POI) that Savi should use to consider a shipment to be trending Late or Early.<br><br>_Example:_ `90` means Savi should consider something _Trending Early_ if projected to arrive more than 90 minutes before scheduled time; _Trending Late_ if projected to arrive more than 90 minutes after the planned arrival.</div>|`Integer`|Defaults to customer's global rules|
|`etaAlertMins`|<div>Number of minutes outside of planned arrival (to this POI) that Savi should use to consider a shipment to be trending Very Late or Very Early.<br><br>_Example:_ `240` means Savi should consider something _Trending Very Early_ if projected to arrive more than 240 minutes before scheduled time; _Trending Very Late_ if projected to arrive more than 240 minutes after the planned arrival.</div>|`Integer`|Defaults to customer's global rules|
|`shipmentInRangeKm`|Savi will alert when the shipment first breaches this number of kilometers from arrival at the shipping point. Leave blank (or `null`) if no alert is desired.|`Decimal`|Defaults to customer's global rules|
