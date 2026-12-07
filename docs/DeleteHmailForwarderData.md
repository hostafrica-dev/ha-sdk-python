# DeleteHmailForwarderData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **str** | Status message indicating the result | 
**address** | **str** | Deleted forwarder source address | [optional] 

## Example

```python
from ha_sdk_python.models.delete_hmail_forwarder_data import DeleteHmailForwarderData

# TODO update the JSON string below
json = "{}"
# create an instance of DeleteHmailForwarderData from a JSON string
delete_hmail_forwarder_data_instance = DeleteHmailForwarderData.from_json(json)
# print the JSON string representation of the object
print(DeleteHmailForwarderData.to_json())

# convert the object into a dict
delete_hmail_forwarder_data_dict = delete_hmail_forwarder_data_instance.to_dict()
# create an instance of DeleteHmailForwarderData from a dict
delete_hmail_forwarder_data_from_dict = DeleteHmailForwarderData.from_dict(delete_hmail_forwarder_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


