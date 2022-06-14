# Description of OpenWX features

Introducing with firmware version from June, 01 2022 there is a new additional config flag available:

Check features.h before compile to use this settings:

#define FEATURE_OPENWX 1
#define FEATURE_MQTT 1
#define FEATURE_API 1

The first option enables OpenWX support, including a special map, adapted links and seperate config options. Due to OpenWX new main protocol MQTT for data transfer from the gateways, this second option must also be activiated.

The third parameter enables/disables the automatic frequency import API from different sources. Currently available are the following hosts supporting generic API:
* api.opnwx.de
* api.wettersonde.net
* api.v2.sondehub.org

Other features will be documented soon.