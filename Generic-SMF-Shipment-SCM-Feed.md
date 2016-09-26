## Background
Data providers who do no use already integrated ERP and TMS shipment management feeds may instead send generic shipment logistics messages (a.k.a, `smf-shipment-x` where `x` is an action) to trigger real-time CEP and analytics.

## Formats Supported
As `smf-shipment-x` messages have nested structure, they must be sent in a format that supports nest of arrays. Savi supports sending of these in the following formats:
* JSON
* XML

CSV is not supported as it does not support self-described, semi-structured data formats.

In addition, users can post these messages to our generic _Notifications Events and Alerts about Things_ server farm (a.k.a. "NEAT") via REST API call. See Swagger for _Applications_ on our [_API Docs_](https://github.com/savitech/api-sdk/wiki/API-Docs) page.
