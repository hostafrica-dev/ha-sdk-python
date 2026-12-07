# ListHmailForwardersRequestContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_id** | **str** | Service ID - must be sent as a string | 

## Example

```python
from ha_sdk_python.models.list_hmail_forwarders_request_content import ListHmailForwardersRequestContent

# TODO update the JSON string below
json = "{}"
# create an instance of ListHmailForwardersRequestContent from a JSON string
list_hmail_forwarders_request_content_instance = ListHmailForwardersRequestContent.from_json(json)
# print the JSON string representation of the object
print(ListHmailForwardersRequestContent.to_json())

# convert the object into a dict
list_hmail_forwarders_request_content_dict = list_hmail_forwarders_request_content_instance.to_dict()
# create an instance of ListHmailForwardersRequestContent from a dict
list_hmail_forwarders_request_content_from_dict = ListHmailForwardersRequestContent.from_dict(list_hmail_forwarders_request_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


