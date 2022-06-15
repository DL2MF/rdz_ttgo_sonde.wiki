# Frequency Import API

The configuration in the QRG tab can be automatically modified with information from several import API servers. This feature is based on distance calculation to filter imported frequency. You must have set static receiver position (in General configuration) or the TTGO has found a valid GPS position from internal GPS.

Parameters:

* Frequency auto import (0=off, 1=active)
* API server URL (api.opnwx.de) = set the import API URL (without http://)
* Check interval (min, ≥ 5 Min.) = the check/import interval
* Max. distance (km, ≤ 150km)  = maximum import distance between 1 to 150 km
* Max. elapsed time (h, ≤ 24h) = latest timestamp age of API sondedata

This feature works completely independent from the Sondehub implementation, but only one import API should be used at the same time to avoid conflicts. 

On the Menu "QRG" tab imported sonde frequencies are marked in the following scheme:
`
### ... fixed channel entries
* [X], "405.700", "Bergen           ", "RS41"]
* [X], "404.500", "Meppen           ", "RS41"]
* [X], "402.010", "Pinneberg        ", "RS41"]
* [X], "405.100", "Meppen_2         ", "RS41"]

### ... imported channels (Prefixes: WS_ wettersonde.net  SH_ Sondehub  OW_ OpenWX.de)
* [X], "402.300", "*WS_T3410542_274", "RS41"]
* [X], "403.910", "*WS_U1460562_337", "RS41"]
* [X], "402.500", "*WS_T1251042_596", "RS41"]
* [X], "402.700", "*WS_T3010252_379", "RS41"]
* [X], "405.300", "*WS_T3850586_250", "RS41"]
* [X], "403.500", "*WS_S3220809_683", "RS41"]

### ... empty avaliable entries:
* [ ], "0.000" "                ", "*API"]
* [ ], "0.000" "                ", "*API"]
* [ ], "0.000" "                ", "*API"]
`