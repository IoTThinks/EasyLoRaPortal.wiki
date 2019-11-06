## 1. Node sends Attribute to Portal
## 1.1 Node sends Attribute to Gateway
* {"DeviceID":{"temp":30, "humid":80}}
* DeviceID is ChipID of node.

## 1.2 Gateway sends Attribute to portal
* [Topic: v1/gateway/attributes]
* {"DeviceID":{"temp":30, "humid":80}}
* DeviceID is device name in portal

## 2. Node sends Telemetry to Portal
## 2.1 Node sends Telemetry to Gateway
* src:"DeviceID", "temp":30, "humid":80
* DeviceID is ChipID of node.

## 2.2 Gateway sends Telemetry to portal
* Gateway to patch rssi and snr at the end of receive LoRa message: src:"DeviceID", "temp":30, "humid":80, "rssi":-70, "snr":10