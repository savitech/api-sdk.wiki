## Background
Data providers who do no use already integrated ERP and TMS shipment management feeds may instead send generic shipment logistics messages. These messages all use a data class known as `shipmentLifecycleEvent`. This data class is analogous to the same structure used to publish messages such as those used to exchange intermediate documents typical used in asynchronous message exchanges between Enterprise Buses, Publish/Subscribe systems, value-added networks, etc. As such, rather than using separate API for each action, `shipmentLifecycleEvent` messages use a single state-less "document" that indicates one or more actions, such as:
* Shipment Creation
* Shipment Start
* Shipment End

## Formats Supported
As `shipmentLifecycleEvent` messages have nested structure, they must be sent in a format that supports nest of arrays. Savi supports sending of these in the following formats:
* JSON
* XML

CSV is not supported as it does not support self-described, semi-structured data formats.

Senders can publish this data to Savi for [API-less ingestion](https://github.com/savitech/api-sdk/wiki/API-less-Ingestion) or they can can post these messages to our generic _Notifications Events and Alerts about Things_ server farm (a.k.a. "NEAT") via REST API call (see Swagger for _Applications_ on our [_API Docs_](https://github.com/savitech/api-sdk/wiki/API-Docs) page).

### Examples
The following two examples are the simplest shipments possible (one-stop, one-mode):

JSON example:
```js
{
  "shipmentLifecycleEvent": {
    "sourceType": "system",
    "sourceId": "[YOUR_SYSTEM_ID]",
    "shipperCode": "[YOUR SHIPPER CODE]",
    "shipmentId": "[YOUR SHIPMENT ID]",
    "references": [
      {
        "type": "billOfMaterials",
        "identifier": "BOM456"
      },
      {
        "type": "bookingNumber",
        "identifier": "BN123"
      }
    ],
    "actionIndicators": [
      "create",
      "start"
    ],
    "asOfUtc": "2017-04-05T20:07:20.550Z",
    "stops": [
      {
        "locationCode": "PLANT123",
        "number": 0,
        "plannedArrivalUtc": null,
        "plannedDepartureUtc": "2017-04-01T12:00:00Z"
      },
      {
        "locationCode": "DC456",
        "number": 1,
        "plannedArrivalUtc": "2017-04T11:00:00Z",
        "plannedDepartureUtc": null
      }
    ],
    "legs": [
      {
        "carrierScac": "AABC",
        "expedited": false,
        "mode": "truck",
        "number": 1
      }
    ]
  }
}
```
XML example (of the same shipment):
```xml
<?xml version="1.0" encoding="UTF-8" ?>
    <shipmentLifecycleEvent>
        <sourceType>system</sourceType>
        <sourceId>[YOUR_SYSTEM_ID]</sourceId>
        <shipperCode>[YOUR SHIPPER CODE]</shipperCode>
        <shipmentId>[YOUR SHIPMENT ID]</shipmentId>
        <references>
            <type>billOfMaterials</type>
            <identifier>BOM456</identifier>
        </references>
        <references>
            <type>bookingNumber</type>
            <identifier>BN123</identifier>
        </references>
        <actionIndicators>create</actionIndicators>
        <actionIndicators>start</actionIndicators>
        <asOfUtc>2017-04-05T20:07:20.550Z</asOfUtc>
        <stops>
            <locationCode>PLANT123</locationCode>
            <number>0</number>
            <plannedArrivalUtc />
            <plannedDepartureUtc>2017-04-01T12:00:00Z</plannedDepartureUtc>
        </stops>
        <stops>
            <locationCode>DC456</locationCode>
            <number>1</number>
            <plannedArrivalUtc>2017-04T11:00:00Z</plannedArrivalUtc>
            <plannedDepartureUtc />
        </stops>
        <legs>
            <carrierScac>AABC</carrierScac>
            <expedited>false</expedited>
            <mode>truck</mode>
            <number>1</number>
        </legs>
    </shipmentLifecycleEvent>
```

## SMF Shipment Create and Shipment Start Exchange Data Dictionary

### Action Indicator
Indication of action desired:

| Field          | Description | Required? | Type | Example |
|:---------------|:------------|:---------:|:----:|:-------------------|
| `actionIndicators` | Array of desired actions: Options are:<br><ul><li>`"create"` - Create a shipment</li><li>`"start"` -Start a Shipment</li></ul> | **Mandatory** | `Array of Action Strings` | `["create", "start"]` | 

The **create** action indicator will build an entire shipment and place it in a `Draft` state. The **start** action indicator will advance a shipment to the `Ready` state. Sending both will create then start the shipment.

### Timestamp
As-of time on which the desired `actionIndicator` occurred:

| Field          | Description | Required? | Type | Example |
|:---------------|:------------|:---------:|:----:|:-------------------|
| `asOfUtc` | Actual time when the `actionIndicator` occurred. | **Mandatory** | `ISO-8601 timestamp as String` | `"2016-06-30T20:26:21.000001Z"` | 

### Shipment Identity
Top-level information identifying the shipment:

| Field          | Description | Required? | Type | Example |
|:---------------|:------------|:---------:|:----:|:-------------------|
| `shipperCode` | Shipper's identity code. Typically stock symbol, SCAC or other industry code. | **Mandatory** | `ASCII String` | `"AAPL"` | 
| `shipmentId` | Unique ID for this shipment, as defined by the shipper. Uses string type to support alpha-numeric characters, leading zeros, etc. | **Mandatory** | `ASCII String` | `"03031234567"` | 
| `referenceIds` | Savi can store multiple reference IDs for the shipment using a name-value pattern. Each of these values are tokenized and indexed (as searchable documents) to enable multiple reference-based Search.<br><br>See _References Array_ below. | Optional | `References Array` | See _References Object_ examples below | 

##### References Object
Savi can store multiple reference IDs for the shipment using a keyname-value pattern. Each of these values are tokenized and indexed (as searchable documents) to enable multiple reference-based Search. If these are used, the sender should send as an array of name value pairs:<br><ul><li>"type": "anyString"</li><li>"identifier": "anyString"</li></ul>Senders can provide _any number_ of referenceType-referenceId pairs. See the above reference examples in JSON and XML.

### Shipping Plan Definition
Each shipment includes two arrays:
* `stops` indicating the planned shipping points (and optional schedule) where shipment will pick-up, drop-off, or trans-ship goods
* `legs` indicating how the shipment will be transported (and tracked) between stops

> The number of stops must be greater than or equal to two shipping points. The number of legs must be equal to the number of stops minus one. Savi supports "milk man" routes where the same stop can occur more than once on a shipment (as long as the same stop is not consecutive).

#### Stops defintion
The `stops` definition is an array consisting of two or more stops, each consisting of the following information:

| Field          | Description | Required? | Type | Example |
|:---------------|:------------|:---------:|:----:|:-------------------|
| `stopNumber` | Sequence number of the stop in the shipment. Should be from `0` to `N` (where `0` is the Origin is `N` is number of legs).<br><br>This is used as a checksum to ensure order is correct. | **Mandatory** | `Integer` | `0` | 
| `locationCode` | Sender's unique location code for the stop. See [SMF Generic POI Feed](https://github.com/savitech/api-sdk/wiki/Generic-SMF-POI-Feed) for more. | **Mandatory** | `String` | `"B625"` | 
| `locationCodeAuthority` | Entity code for the jurisdiction of the `locationCode`. If this is omitted, Savi will assume the stop is on the customer's list of registered POIs (see [SMF Generic POI Feed](https://github.com/savitech/api-sdk/wiki/Generic-SMF-POI-Feed)). Customers can also use the following _global_ location code authorities:<br><ul><li>`"IATA"` - To indicate an IATA airport code </li><li>`"ICAO"` - To indicate a ICAO airport code</li><li>`"UNLOCODE"` - To indicate a UNLOCODE marine port code</li></ul> | _Optional_ | `String` | `"UNLOCODE"` | 
| `plannedArrivalUtc` | Date-time the vessel is expected to arrive at this stop for pickup or drop-off. | Optional | `ISO-8601 timestamp as String` | `"2016-06-20T06:00:00-0400"` | 
| `plannedDepartureUtc` | Date-time the vessel is expected to leave from this stop. | Optional | `ISO-8601 timestamp as String` | `"2016-06-20T11:00:00-0400"` | 

#### `legs` defintion
The `legs` definition is an array consisting of one more legs, each consisting of the following information:

| Field          | Description | Required? | Type | Example |
|:---------------|:------------|:---------:|:----:|:-------------------|
| `legNumber` | Sequence number of the stop in the shipment. Should be from `0` to `N` (where `0` is the Origin is `N` is number of legs).<br><br>This is used as a checksum to ensure order is correct. | **Mandatory** | `Integer` | `0` | 
| `locationCode` | Sender's unique location code for the stop. See [SMF Generic POI Feed](https://github.com/savitech/api-sdk/wiki/Generic-SMF-POI-Feed) for more. | **Mandatory** | `String` | `"B625"` | 
| `locationCodeAuthority` | Entity code for the jurisdiction of the `locationCode`. If this is omitted, Savi will assume the stop is on the customer's list of registered POIs (see [SMF Generic POI Feed](https://github.com/savitech/api-sdk/wiki/Generic-SMF-POI-Feed)). Customers can also use the following _global_ location code authorities:<br><ul><li>`"IATA"` - To indicate an IATA airport code </li><li>`"ICAO"` - To indicate a ICAO airport code</li><li>`"UNLOCODE"` - To indicate a UNLOCODE marine port code</li></ul> | _Optional_ | `String` | `"UNLOCODE"` | 
| `plannedArrival` | Date-time the vessel is expected to arrive at this stop for pickup or drop-off. | Optional | `ISO-8601 timestamp as String` | `"2016-06-20T06:00:00-0400"` | 
| `plannedDeparture` | Date-time the vessel is expected to leave from this stop. | Optional | `ISO-8601 timestamp as String` | `"2016-06-20T11:00:00-0400"` | 
| `arrivingMode` | Planned transport mode for vessel arriving at this stop. Options are:<br><ul><li>air</li><li>ocean</li><li>truck</li><li>rail</li><li>intermodal</li></ul> | Optional | `ASCII String` | `"truck"` | 
| `arrivingCarrierCode` | Carrier code for vessel planned to arrive at this stop | Optional | `ASCII String` | `"ACME"` | 
| `arrivingVesselId` | ID of vessel planned to arrive at this stop. Globally unique IDs (e.g., IMO, VIN) are preferred. Uses string type to support alpha-numeric characters, leading zeros, etc. Must use UTF-8 if not ASCII. | Optional | `String` | `"1GKS2CKJ8FR528193"` | 
| `arrivingVesselExpedited` | Indicator that the arriving vessel using expedited transport. Defaults to `false` if not specified. | Optional | `Boolean` | `false` | 
| `arrivingTrackingDevicedId` | Identifier of Parent (or Master) device used for sensor-based tracking. Typically a cellular IMEI number. | Optional | `ASCII String` | `"356938035643809"` | 
| `arrivingEtaTimesSubscriber` | Indicator that the sender wish to have ETA computation updates sent back to its registered ingestion point for travel to this stop. Defaults to `false` if not specified. | Optional | `Boolean` | `false` | 
| `arrivingEtaEventsSubscriber` | Indicator that the sender wish to have ETA events (e.g., `TrendingLate`) sent back to its registered ingestion point for travel to this stop. Defaults to `false` if not specified. | Optional | `Boolean` | `false` | 
| `milestoneEventSubscriber` | Indicator that the sender wish to have milestone events (e.g., `ShippingPointArrival`, `ShippingPointDeparture`) sent back to its registered ingestion point for travel to and from this stop. Defaults to `false` if not specified. | Optional | `Boolean` | `true` | 
| `references` | Stop-specific references. See _References Array_ below. | Optional | `References Array` | See _References Array_ examples below | 

## SMF Shipment End Contents
The **`smf-shipment-end`** message will transition the shipment to a state of `ENDED`. This "turns off" ingestion of new data for the shipment and triggers wrap-up analytic summary (including Lambda-based replay of data to re-sort out-of-order and highly-delayed data to enhance analytic accuracy).

> Note: If a sender ends a shipment before all milestones are reached then the shipment will 1) not have sufficient data for a full summary and – hence – 2) have fewer analytic summary options available.

The **`smf-shipment-end`** message will include the following elements:

| Field          | Description | Required? | Type | Example |
|:---------------|:------------|:---------:|:----:|:-------------------|
| `shipperCode` | Shipper's identity code. Typically stock symbol, SCAC or other industry code. | **Mandatory** | `ASCII String` | `"AAPL"` | 
| `shipmentId` | Unique ID for this shipment, as defined by the shipper. Uses string type to support alpha-numeric characters, leading zeros, etc. | **Mandatory** | `ASCII String` | `"03031234567"` | 
| `actualEnd` | Actual time the shipment should be considered moving into `Ended` status. | **Mandatory** | `ISO-8601 timestamp as String` | `"2016-06-30T20:26:21.000001Z"` | 
| `plannedEnd` | Planned time the shipment should be moved from `InTransit` to `Ended` status. | Optional | `ISO-8601 timestamp as String` | `"2016-06-30T20:00:00Z"` | 
| `triggerEvent` | Name of event (in `ClassCamelCase`) that "triggered" the end action. Used by customers who tie specific SCM events to shipment lifecycle | Optional | `String` | `"GoodsReceipt"` | 
| `referenceIds` | Savi can store multiple reference IDs for the shipment using a name-value pattern. Each of these values are tokenized and indexed (as searchable documents) to enable multiple reference-based Search.<br><br>See _References Array_ below. | Optional | `References Array` | See _References Array_ examples below | 

