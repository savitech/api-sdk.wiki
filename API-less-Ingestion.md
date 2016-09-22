## API-less Concept
Savi uses an "API-less" approach to ingestion of data. Simply send data, in any content encoding type, in any format to our _Internet Of Things Adaptor_ (IoTA) endpoint server farm, and we will ingest the data. All that you need is a valid URL, *publication key* (a.k.a. pubKey), and password. You can then send whatever data you wish to our endpoint farm, one one of our support protocols:

| Protocol | URL | Authentication |
|:--------:|:----|:---------------------------------|
| [HTTPS](https://github.com/savitech/api-sdk/wiki/FTP-Response-Codes) | `https://iota-https.savi.io` | In header, send `username=pubKey`, `password=password` |
| [FTPS](https://github.com/savitech/api-sdk/wiki/FTP-Response-Codes) | `ftps://iota-ftps.savi.io` | `Logon ID = pubKey`, `Logon Password = password` |
| GPRS | `tcp://iota-gprs.savi.io:xxxx` | Contact Savi Support for sensor-specific details |

_See our [REST API Standards](https://github.com/savitech/api-sdk/wiki/Savi-API-Standards) and respective protocols for response codes and additional instructions._ 

