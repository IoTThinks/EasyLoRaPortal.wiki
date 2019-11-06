## 1. Node sends Telemetry to Portal
## 1.1 Node sends Telemetry to Gateway
* {"DeviceID":{"temp":"30", "humid":80}}
* DeviceID is ChipID of node.

## 1.2 Gateway sends Telemetry to portal
* [Topic: v1/gateway/attributes]
* {"DeviceID":{"temp":"30", "humid":80}}
* DeviceID is device name in portal