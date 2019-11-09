## 1. Portal Control Widget sends control message to node
### 1.1 From Portal to gateway
* [Topic: v1/gateway/rpc]
* {"device":"DeviceID","data":{"id":207,"method":"setP1","params":false}}

### 1.2 From gateway to node
* {"device":"DeviceID","data":{"id":207,"method":"setP1","params":false}}
* device is received node (aka. dst) 
* Only process message with its own DeviceID. To drop message if DeviceID is not matched.
* Keep "id" to response back.
* To process message with received "method" and "params"

### 1.3 From node back to gateway
TBD

### 1.4 From gateway back to Portal
TBD

## 2. Term Info - From Portal RPC Shell to Node (Not in used)
### 2.1 From Portal to gateway
* [Topic: v1/gateway/rpc]
* {"device":"Device C","data":{"id":147,"method":"getTermInfo"}}

### 2.2 From Gateway to Node
* {"device":"Device C","data":{"id":147,"method":"getTermInfo"}}
* To response ChipID?

## 3. From Portal RPC Shell to Node (Not in used)
Ref: https://github.com/thingsboard/thingsboard/issues/741

### 3.1 From Portal to gateway
* Key in "setP1 false"
* [Topic: v1/gateway/rpc]
* {"device":"Device C","data":{"id":50,"method":"sendCommand","params":{"command":"setP1 false"}}}

### 3.2 From Gateway to Node
* {"device":"Device C","data":{"id":50,"method":"sendCommand","params":{"command":"setP1 false"}}}
* To keep "id" to response
* To process method "sendCommand" and actually "command"

## 4. From Portal RPC Debug Terminal to Node
Equivalent to commands issued by Control Widgets.

### 4.1 From Portal to gateway
* [Topic: v1/gateway/rpc]
* Key in "setP1 false"
* {"device":"Device C","data":{"id":251,"method":"setP1","params":"false"}}

### 4.2 From Gateway to Node
* "dst":"Device C","id":251,"method":"setP1","params":"false"

### 4.3 From Node back to gateway
* RPC response: "src":"Device C","id":251, act:"rpc", "data":{"success": true}
* Attribute response: "src":"Device C","id":251, "act":"att", "data":{"p1":"true","p2":"false"}
* Telemetry response: "src":"Device C","id":251, "act":"tmt", "data":{"temp":301,"humid":90}
* data is string or json string

### 4.4 From gateway back to portal
* {"device": "Device C", "id": 251, "data": {"success": true}}

## 5. Gateway to poll node for telemetry data
### 5.1 Gateway to send polling request
* * "dst":"Device C","id":251,"method":"poll","params":"tmt"

### 5.2 Node to reply gateway with telemetry data
* "src":"Device C","id":251, "act":"tmt", "data":{"temp":301,"humid":90}
