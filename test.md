
**　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　**![](media/image1.png){width="1.5689654418197725in"
height="0.6078007436570428in"}

OpenBlocks IoT Family

PD　Handler　JSON

Format　List

![](media/image2.png){width="3.9493952318460193in"
height="3.2992125984251968in"}

**Ver.3.1.0**

**Plat\'Home Co., Ltd.**

-   **About trademarks**

&nbsp;

-   Company names, product names and other names in this document may be
    trademarks or registered trademarks of each company.

-   Other proper names such as product names in this document are
    trademarks or registered trademarks of each company.

&nbsp;

-   **Before use**

&nbsp;

-   It is prohibited to reprint the contents of this document in whole
    or in part without prior consent.

-   The contents of this document are subject to change without notice.

-   Although we make our best efforts to ensure the accuracy of this
    document, please contact our support center if you find
    typographical errors or other mistakes.\
    The latest version of this document can be downloaded from our
    website.

-   Note in advance that this device is not assumed to be used in in
    fields with fatal dangers.

-   Note in advance that we bear no responsibility for any damages and
    lost earnings resulting from operation of this device.

-

**\
**

**Table of Contents**

[[1.]{.underline} [PD Handler BLE (Node.js)]{.underline}
4](#pd-handler-ble-node.js)


[[1.1.]{.underline} [Beacon]{.underline} 4](#beacon)


1.  PD Handler BLE (Node.js)
    ========================

    1.  Beacon
        ------

■Data Sample

```
+------------------------------------------------+  
| {                                              |  
|                                                |  
|    "time":" 2017-12-08T15:00:04.549+09:00",    |  
|                                                |  
|    "deviceId":" e9c8dd35ee18",                 |  
|                                                |  
|    "appendixInfo":" G8H00012",                 |  
|                                                |  
|    "rssi":-88,                                 |  
|                                                |  
|    "type":"iBeacon",                           |  
|                                                |  
|    "data":" 0201040c0946434c20426561636f6e31", |  
|                                                |  
|    "localname":"beacon",                       |  
|                                                |  
|    "status":"in"                               |  
|                                                |  
| }                                              |  
+------------------------------------------------+  
```

|  \#  | JSON Key      | Description                         |  Data Type |  Always  | Remarks  
---|---|---|---|---|---  
|  1  |  time          | Timestamp of data                    | String    |  〇      | ISO8601 extended format
|  2  |  deviceId      | Device ID                            | String    |  〇      | Excluding ":" from the device address, lower case value.
|  3  |  appendixInfo  | Appendix Information                 | String    |          | Value set in Web UI.
|  4  |  rssi          | Received signal strength indication  | Integer   |  〇 |
|  5  |  type          | Beacon type                          | String    |         |  Value set in Web UI.
|  6  |  data          | Body of the data                     | String    |          | Hexadecimal data
|  7  |  localname     | Local name                           | String      |        | Value set in Web UI.
|  8  |  status        | Beacon status                        | String    |          | Displayed by beacon control type. ("In\'"or "out")
|  ex |  User define   | User defined                         | String     |         | Value set in Web UI.



![\[test image\]](https://github.com/plathome/docs/blob/master/image/%E3%81%B5%E3%82%9A%E3%82%89%E3%81%A3%E3%81%A8%E5%90%9B%E3%81%B8%E3%82%99%E3%81%9F1C%E7%B8%A6.jpg)

[markdown](/https://github.com/plathome/docs/wiki/test/)