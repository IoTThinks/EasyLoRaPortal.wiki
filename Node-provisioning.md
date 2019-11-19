## Get list of nodes
* Gateway to get information from Portal.
* Subscribe: v1/devices/me/attributes/response/+
* Publish: v1/devices/me/attributes/request/<id>
* Publish data to get number of nodes: {"sharedKeys":"TotalNodes"}. Response is "{"shared":{"TotalNodes":7}}"
* Publish data to get id of node1: {"sharedKeys":"Node1"}. Response is {"shared":{"Node1":"BCDDC2C31684"}}
* Gateway will poll the nodes based on the id