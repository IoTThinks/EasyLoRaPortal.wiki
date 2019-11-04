## Portal Control Widget sends control message to node
### From Portal to gateway
* [Topic: v1/gateway/rpc]
* {"device":"DeviceID","data":{"id":207,"method":"setP1","params":false}}

### From gateway to node
* {"device":"DeviceID","data":{"id":207,"method":"setP1","params":false}}
* device is received node (aka. dst) 
* Only process message with its own DeviceID
* Keep "id" to response back.
* To process message with received "method" and "params"