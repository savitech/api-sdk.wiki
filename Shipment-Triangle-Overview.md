## The Shipment Triangle (like a Stool)
For all intents and purposes, one needs three pieces of data for shipment analytics (from track-and-trace to ETA to performance analytics):
* **Shipment Definition** contains all of the information about the shipment plan that ties transport of goods from and origin to one or more locations. Shipments can be simple point-to-point deliveries or complex entities with multiple legs, segments, modes, etc.  The more information the definition contains more analytics can be performed and the more knowledge can be gained.
* **Points of Interest (POIs)** that identify where goods are taken from or to. A POI not only consists of a location (address or GPS coordinate) but also a reference identity used to triangulate shipment and event data.
* **Tracking Method(s)** that indicates what is happening on the shipment.  Events can range from simple location updates to complex sensor messages to milestone event messages from the operator (e.g., Picked Up Goods at Delivery Site).

![](https://github.com/savitech/api-sdk/blob/master/docs/graphics/shipmentTriangle.png)

> These three pieces of data essentially form a three-legged stool.  If you lack any single leg, the stool falls down. If you cannot connect the legs, the stool collapses (imagine the legs spreading out on a stool as you sit on it).

## Sources of Data for the Shipment Triangle


| Stool Leg           | Purposes | Critical Linkages | Generic SMF Format |
|:--------------------|----|---------------------------------|---|
| **Shipment Definition** | Defines what the shipment is, who the involved parties are, and what is going where (and when) | <ul><li>Shipment ID to Shipper</li><li>Shipment ID to Plan and POIs</li><li>Optional Vessel and Carrier IDs</li></ul> | [Generic SMF Shipment SCM Feed](https://github.com/savitech/api-sdk/wiki/Generic-SMF-Shipment-SCM-Feed) |
| **Read Data** | Defines what happened (e.g., geolocation updates, events, measures)  | <ul><li>Read to Timestamp</li><li>Read to Shipment ID (or Vessel ID)</li><li>Optional Read to Events, Affiliated Parties, Vessels, Assets, etc.</li></ul> | [Generic SMF Telematics Feed](https://github.com/savitech/api-sdk/wiki/Generic-SMF-Telematics-Feed) | 
| **POI Data** | Defines the points of interest where shipments, vessels, and assets travel to, are stored at, or should avoid  | <ul><li>Affiliate Entity to POI</li><li>Affiliate Reference IDs (and aliases) for POIs</li><li>POI to location</li><li>POI to business attributes</li></ul> | [Generic POI Feed](https://github.com/savitech/api-sdk/wiki/Generic-SMF-POI-Feed) | 