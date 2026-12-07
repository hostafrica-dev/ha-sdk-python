# DeleteHmailForwarderRequestContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_id** | **str** | Service ID - must be sent as a string | 
**address** | **str** | Forwarder source address to remove | 

## Example

```python
from ha_sdk_python.models.delete_hmail_forwarder_request_content import DeleteHmailForwarderRequestContent

# TODO update the JSON string below
json = "{}"
# create an instance of DeleteHmailForwarderRequestContent from a JSON string
delete_hmail_forwarder_request_content_instance = DeleteHmailForwarderRequestContent.from_json(json)
# print the JSON string representation of the object
print(DeleteHmailForwarderRequestContent.to_json())

# convert the object into a dict
delete_hmail_forwarder_request_content_dict = delete_hmail_forwarder_request_content_instance.to_dict()
# create an instance of DeleteHmailForwarderRequestContent from a dict
delete_hmail_forwarder_request_content_from_dict = DeleteHmailForwarderRequestContent.from_dict(delete_hmail_forwarder_request_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


