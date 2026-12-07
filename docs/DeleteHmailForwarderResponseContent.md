# DeleteHmailForwarderResponseContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**OperationStatus**](OperationStatus.md) |  | 
**data** | [**DeleteHmailForwarderData**](DeleteHmailForwarderData.md) |  | 

## Example

```python
from ha_sdk_python.models.delete_hmail_forwarder_response_content import DeleteHmailForwarderResponseContent

# TODO update the JSON string below
json = "{}"
# create an instance of DeleteHmailForwarderResponseContent from a JSON string
delete_hmail_forwarder_response_content_instance = DeleteHmailForwarderResponseContent.from_json(json)
# print the JSON string representation of the object
print(DeleteHmailForwarderResponseContent.to_json())

# convert the object into a dict
delete_hmail_forwarder_response_content_dict = delete_hmail_forwarder_response_content_instance.to_dict()
# create an instance of DeleteHmailForwarderResponseContent from a dict
delete_hmail_forwarder_response_content_from_dict = DeleteHmailForwarderResponseContent.from_dict(delete_hmail_forwarder_response_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


