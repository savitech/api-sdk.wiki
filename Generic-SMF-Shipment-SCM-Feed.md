## Background

Senders will typically publish data to Savi for [API-less ingestion](https://github.com/savitech/api-sdk/wiki/API-less-Ingestion) and let Savi handle the heavy lifting of mapping data to fields our system is expecting.

Alternatively, if your system does not have an already defined format or if you decide to send messages in Savi's format that works for us also.  Our `shipmentLifecycleEvent` messages use a single state-less "document" that indicates one or more actions for Shipments, such as:
* Shipment Creation - Initial message, defaults as a Draft state waiting to be started.
* Shipment Start - Starts the shipment tracking.  Most often included along with create in the same, single message.
* Shipment End -  This "turns off" ingestion of new data for the shipment and triggers wrap-up analytic summary (including Lambda-based replay of data to re-sort out-of-order and highly-delayed data to enhance analytic accuracy).  

Note: If a sender ends a shipment before all milestones are reached then the shipment will 1) not have sufficient data for a full summary and – hence – 2) have fewer analytic summary options available.

## Formats Supported
As `shipmentLifecycleEvent` messages have nested structure, they must be sent in a format that supports nest of arrays. Savi supports sending of these in the following formats:
* JSON
* XML

CSV is not supported as it does not support self-described, semi-structured data formats.

## SMF Shipment Create and Shipment Start Exchange Data Dictionary
The **create** action indicator will build an entire shipment and place it in a `Draft` state. The **start** action indicator will advance a shipment to the `Ready` state. 

### Examples
The following two examples are the simple shipments with one stop and a single transportation mode:

In JSON:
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
    "asOfUtc": "20??-04-01T00:07:20.550Z",
    "stops": [
      {
        "locationCode": "PLANT123",
        "number": 0,
        "plannedDepartureUtc": "20XX-04-01T12:00:00Z"
      },
      {
        "locationCode": "DC456",
        "number": 1,
        "plannedArrivalUtc": "20XX-04-07T11:00:00Z",
      }
    ],
    "legs": [
      {
        "carrierScac": "AABC",
        "mode": "truck",
        "number": 1
      }
    ]
  }
}
```
In XML:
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
        <asOfUtc>20??-04-01T00:07:20.550Z</asOfUtc>
        <stops>
            <locationCode>PLANT123</locationCode>
            <number>0</number>
            <plannedDepartureUtc>2017-04-01T12:00:00Z</plannedDepartureUtc>
        </stops>
        <stops>
            <locationCode>DC456</locationCode>
            <number>1</number>
            <plannedArrivalUtc>2017-04T11:00:00Z</plannedArrivalUtc>
        </stops>
        <legs>
            <carrierScac>AABC</carrierScac>
            <mode>truck</mode>
            <number>1</number>
        </legs>
    </shipmentLifecycleEvent>
```

Example Shipment End:
```js
{
  "shipmentLifecyleEvent": {
    "shipperCode": "[YOUR_SHIPPER_CODE]",
    "shipmentId": "[YOUR_SHIPMENT_ID]",
    "sourceId": "[YOUR_SYSTEM_ID or USER_ID]",
    "sourceType": "operator",
    "actionIndicators": [
      "end"
    ],
    "asOfUtc": "20??-04-08T12:15:21Z"
  }
}
```

##### References Object
Savi can store multiple references for the shipment using a name-value pattern.  Senders can provide _any number_ of referenceType-referenceId pairs to either help identify their shipments or track useful information about their shipments beyond our standard fields.  Each of these values are indexed along with the shipment to support various searching capabilities.

Further details will be shared when working with the Savi team on your integration.