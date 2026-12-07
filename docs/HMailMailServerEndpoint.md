# HMailMailServerEndpoint


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **str** | Hostname | 
**port** | **int** | Port | 
**security** | **str** | Security (e.g. SSL/TLS or STARTTLS) | 

## Example

```python
from ha_sdk_python.models.h_mail_mail_server_endpoint import HMailMailServerEndpoint

# TODO update the JSON string below
json = "{}"
# create an instance of HMailMailServerEndpoint from a JSON string
h_mail_mail_server_endpoint_instance = HMailMailServerEndpoint.from_json(json)
# print the JSON string representation of the object
print(HMailMailServerEndpoint.to_json())

# convert the object into a dict
h_mail_mail_server_endpoint_dict = h_mail_mail_server_endpoint_instance.to_dict()
# create an instance of HMailMailServerEndpoint from a dict
h_mail_mail_server_endpoint_from_dict = HMailMailServerEndpoint.from_dict(h_mail_mail_server_endpoint_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


