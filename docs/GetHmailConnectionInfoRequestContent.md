# GetHmailConnectionInfoRequestContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_id** | **str** | Optional HMailPlus service id for context; settings are the same for all HMailPlus mailboxes | [optional] 

## Example

```python
from ha_sdk_python.models.get_hmail_connection_info_request_content import GetHmailConnectionInfoRequestContent

# TODO update the JSON string below
json = "{}"
# create an instance of GetHmailConnectionInfoRequestContent from a JSON string
get_hmail_connection_info_request_content_instance = GetHmailConnectionInfoRequestContent.from_json(json)
# print the JSON string representation of the object
print(GetHmailConnectionInfoRequestContent.to_json())

# convert the object into a dict
get_hmail_connection_info_request_content_dict = get_hmail_connection_info_request_content_instance.to_dict()
# create an instance of GetHmailConnectionInfoRequestContent from a dict
get_hmail_connection_info_request_content_from_dict = GetHmailConnectionInfoRequestContent.from_dict(get_hmail_connection_info_request_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


