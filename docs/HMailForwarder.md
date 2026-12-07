# HMailForwarder


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**address** | **str** | Forwarder source address | [optional] 
**forward_to** | **List[str]** | Destination addresses | [optional] 

## Example

```python
from ha_sdk_python.models.h_mail_forwarder import HMailForwarder

# TODO update the JSON string below
json = "{}"
# create an instance of HMailForwarder from a JSON string
h_mail_forwarder_instance = HMailForwarder.from_json(json)
# print the JSON string representation of the object
print(HMailForwarder.to_json())

# convert the object into a dict
h_mail_forwarder_dict = h_mail_forwarder_instance.to_dict()
# create an instance of HMailForwarder from a dict
h_mail_forwarder_from_dict = HMailForwarder.from_dict(h_mail_forwarder_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


