## Background
This feed defines how customers alias many POI references to single uniqued codes. This is frequently done with large shipping sites where many dock IDs are associated to single, user-friendly shipping site ID.

![](https://github.com/savitech/api-sdk/blob/master/docs/graphics/aliasing_ship_to_points.jpg)

For example, any time Savi process shipment sent to `PB625C` or `PB625`, we should alias these locations (and organize the data for easy look up) under the [POI](https://github.com/savitech/api-sdk/wiki/Generic-SMF-POI-Feed) site reference of `EASTERN DISTRIBUTION CENTER [B625]`.

> Note: If a customer provides no aliases, Savi will treat each [POI](https://github.com/savitech/api-sdk/wiki/Generic-SMF-POI-Feed) as unique and distinct for data organization purposes.

## Formats Supported
Data providers can send **reference-alias-definition** data in any of three formats:
* JSON
* XML
* CSV

Note: The CSV must include a header row to enable us to guard against ordering issues.

## Contents
Each **reference-alias-definition** will include the following elements: 

| Field          | Description | Required? | Type | Example |
|:---------------|-------------|:---------:|:-----:|--------------------|
| `referenceId` | Customer's internal reference ID for the POI | **Mandatory** | `String` | `"PB625C"` | 
| `aliasId ` | Customer's preferred alias for the reference ID | **Mandatory** | `String` | `"B625"` |