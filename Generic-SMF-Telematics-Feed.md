## Background
Some data providers cannot send commercial standard ASC X12 or are not using cellular- (or satellite-) enabled sensors. To provide geoinference-based visibility services for them, we support ingestion using a simplified standard geolocation message (a.k.a. **gen-telematics**).

## Formats Supported
Data providers can send **gen-telematics** data in any of three formats:

* JSON
* XML
* CSV

Any CSV transfer must include a header row with column names matching the field name exactly to enable us to guard against ordering issues.

## Contents
Each **gen-telematics** message will include the following elements:

### Vessel Information
Vessel identity must be unique in order to correctly link vessel data to shipments, cargo, etc.

> Note: Senders must include _at least one_ of the following: `vesselId`, `vesselLicenseTag`, `vesselName`, or `vesselCallSign`. A true globally unique `vesselId` is preferred. If this is not provided, Savi will attempt to map other IDs to a true unique `vesselId` in our _Thing-Pair Registry_.

| Field          | Description | Required? | Type | Example |
|:---------------|-------------|:---------:|:-----:|--------------------|
| `vesselIdAuthority` | <div>Code indicating the entity or authority under which the `vesselId` is unique. For example:<br><br><ul><li>If the vesselId is a carrier vessel number (e.g., `66172`) then the `vesselIdAuthority` could be the carrier's SCAC code</li><li>If the vesselId is a license tag ID, then the `vesselIdAuthority` would need to be the legal authority (e.g., `"US-CA"`)</li><li>If the vesselId is a true global ID (e.g., IMO), then the `vesselIdAuthority` can be set to `"__GLOBAL__"`. `UNLOCODE`, `IATA`, and `ICAO` are also accepted global authority codes.</li></ul></div> | Optional | `String` | `"SOLAS"` |
| `vesselId` | Vessel ID. Globally unique IDs (e.g., IMO, VIN). Uses string type to support alpha-numeric characters, leading zeros, etc. | **Mandatory** | `ASCII String` | `"9446180"` |
| `vesselLicenseTag` | Vessel License plate or Tag. Uses string type to support alpha-numeric characters, leading zeros, etc. <br><br>_Note: Must send data in UTF-8 character set if not sending data in ASCII._ | Optional | `String` | `"1HWH-491"` |
| `vesselName` | Vessel Name. Uses string type to support alpha-numeric characters, leading zeros, etc. <br><br>_Note: Must send data in UTF-8 character set if not sending data in ASCII._ | Optional | `String` | `"ZHOU SHAN HAI"` |
| `vesselCallSign` | Vessel Call Sign. Uses string type to support alpha-numeric characters, leading zeros, etc. <br><br>_Note: Must send data in UTF-8 character set if not sending data in ASCII._ | Optional | `ASCII String` | `"3EUZ7"` |
| `vesselOperatorId` | Vessel Operator ID (ID of driver, captain, etc.). Usually an anonymized ID. | Optional | `String` | `"21313"` | 
| `vesselTelematicsId` | Unique ID of the telematics device used to transmit sensor data on the vessel. Typically a parent or in-vehicle sensor ID. Typically an IMEI or MMSI number. | Optional | `ASCII String` | `"356329000"` |
| `vesselSpeedKph` | Vessel speed (in kilometers per hour) at time of read. | Optional | `Decimal` | `39.2` | 
| `vesselHeadingDecimalDeg` | Vessel heading (in degrees), where `0` means True North. | Optional | `Decimal` | `17.2` | 
| `vesselOdometerKm` | Vessel odometer reading (in kilometers) at time of read. | Optional | `Decimal` | `9999.9` | 
| `vesselStatus` | Vessel Status. Open placeholder string in either `CamelClassCase` or `ALL_CAPS_UNDERSCORE` format. | Optional | `ASCII String` | `"UnderMaintenance"` | 

### Linked Shipment Information
Providing additional shipper and carrier data (including alternative reference IDs) enhances the analytics Savi can provide its customers.

> Note: If the sender provides a `shipperCode` and `shipmentId`, then Savi will use this to link the vessel's data to a shipment instead of attempting to pair the vessel to one or more shipments via our global _Thing-Pair Registry_.

| Field          | Description | Required? | Type | Example |
|:---------------|-------------|:---------:|:-----:|--------------------|
| `shipmentId` | Unique Shipment ID as identified by the shipper. Uses string type to support alpha-numeric characters, leading zeros, etc. | Optional | `ASCII String` | `"03031234567"` | 
| `shipperCode` | Shipper's identity code. Typically stock symbol, SCAC or other industry code | Optional | `ASCII String` | `"AAPL"` | 
| `carrierCode` | Carrier's identity code. Typically this is SCAC or equivalent | Optional | `ASCII String` | `"ACME"` | 
| `referenceId` | Carrier's reference ID for the shipment. Can be any reference type. Uses string type to support alpha-numeric characters, leading zeros, etc. | Optional | `ASCII String` | `"BOL-1234"` | 

*Note:* The sender must provide either a `shipperCode` or `carrierCode` (to ensure uniqueness). Both can be provided (often required for telematics data from 3PLs and other expeditors).


### Linked Cargo Information
Cargo data is used to provide deeper analytics and performed added linking between manifests, EDI transaction sets, etc.

| Field          | Description | Required? | Type | Example |
|:---------------|-------------|:---------:|:-----:|--------------------|
| `containerId` | Container code, if applicable. Examples include [SSCC](http://www.gs1.org/serial-shipping-container-code-sscc) or [ISO 6346 BIC](https://en.wikipedia.org/wiki/ISO_6346) codes. | Optional | `ASCII String` | `"007189085627231896"` | 
| `sealId` | Security seal ID, if applicable. Uses string type to support alpha-numeric characters, leading zeros, etc. | Optional | `ASCII String` | `"0101212121"` | 


### Timestamp Information
> Timestamp of the read is absolutely essential for visibility and analytics Savi support several formats. Senders need to provide **one** of the following sets:

| Field          | Description | Type | Example |
|:---------------|-------------|:-----:|--------------------|
| `timestampIso8601` | <div>[ISO 8601 timestamp (with timezone)](https://www.w3.org/TR/NOTE-datetime) in complete date and time format with time zone offset. Savi's preferred format. Senders can provide up to micro-second resolution.<br>_Note: Time zone must be provide (all ISO 8601 timezone offsets are supported)._</div>| `ISO 8601 String` | `"2016-06-30T20:26:21.000001Z"` | 
| `timestampUnix` | <div>Standard Unix timestamp. Savi's second most preferred format. Senders can provide second- or millisecond-level resolution.<br>_Note: All Unix timezones are assumed to be in UTC time, as per the the Unix standard_</div> | `Integer` | `1467318380 ` | 
| `timestampUtcDate`<br>`timestampUtcTime` | <div>UTC Date-Time tuple (two CSV columns, two JSON elements, etc.). Savi's next preferred format:<br><br><ul><li>Dates are in string format `"YYYYMMDD"` with no delimiter</li><li>Times are in string format `"HHMMSS"` with no delimiter. Senders can also send `"HHMM"` format (if so, Savi will assume `00` seconds)</li></div> | `"YYYYMMDD" String`<br>`"HHMMSS" or "HHMM" String` | `"20160630"`<br>`"202621"` | 
| `timestampLocalDate`<br>`timestampLocalTime` | <div>Local Date-Time tuple (two CSV columns, two JSON elements, etc.). Savi geospatial algorithms can convert naive times to timestamps with time zone if geolocation data is also provided:<br><br><ul><li>Dates are in string format `"YYYYMMDD"` with no delimiter</li><li>Times are in string format `"HHMMSS"` with no delimiter. Senders can also send `"HHMM"` format (if so, Savi will assume `00` seconds)</li></div> | `"YYYYMMDD" String`<br>`"HHMMSS" or "HHMM" String` | `"20160630"`<br>`"162621"` | 

### Geolocation Information
> Geolocation data is critical to geoinferencing and for conversion of naive timestamps to timestamps with time zone. Senders supporting geoinference-based analytics need to send **one** of the following sets:

| Field          | Description | Type | Example |
|:---------------|-------------|:-----:|--------------------|
| `latitudeDecimalDeg`<br>`longitudeDecimalDeg` | Latitude and longitude tuple (two CSV columns, two JSON elements, etc.) in decimal degrees (signed `DDD.DDDD`) format.<br>_This is Savi's preferred format._ | `Decimal` | `38.8043`<br>`-77.0924` |
| `latitudeDecimalMin`<br>`longitudeDecimalMin` | Latitude and longitude tuple (two CSV columns, two JSON elements, etc.) in GPS-standard decimal minutes (signed `DDD,MM.MMMM`) format. | `DDD,MM.MMMM" String` | `"38,48.2580"`<br>`"-77,05.5440"` |
| `latitudeDegMinSec`<br>`longitudeDegMinSec` | Latitude and longitude tuple (two CSV columns, two JSON elements, etc.) in degrees/minutes/seconds (signed `DDDMMSS`) format.<br>_Savi only supports whole seconds-level resolution._ | `"DDDMMSS" String` | `"385816"`<br>`"-770533"` |

### Linked Event Information
Savi allows senders to include event information (one event per data read). If no event is provided, Savi will treat the feed as a geolocation update (i.e., no event: just location and time for a given shipment).

| Field          | Description | Required? | Type | Example |
|:---------------|-------------|:---------:|:-----:|--------------------|
| `eventCode`    | Event name or code in either `CamelClassCase` or `ALL_CAPS_UNDERSCORE` format.<br><br>_Note: This can be used to convey events such as ASC X12 status update (e.g., `"X1NS"`)_ | Optional | `ASCII String` | `"IGNITION_ON"` |