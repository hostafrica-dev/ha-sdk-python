# GetHmailServiceInfoRequestContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_id** | **str** | Service ID - must be sent as a string | 

## Example

```python
from ha_sdk_python.models.get_hmail_service_info_request_content import GetHmailServiceInfoRequestContent

# TODO update the JSON string below
json = "{}"
# create an instance of GetHmailServiceInfoRequestContent from a JSON string
get_hmail_service_info_request_content_instance = GetHmailServiceInfoRequestContent.from_json(json)
# print the JSON string representation of the object
print(GetHmailServiceInfoRequestContent.to_json())

# convert the object into a dict
get_hmail_service_info_request_content_dict = get_hmail_service_info_request_content_instance.to_dict()
# create an instance of GetHmailServiceInfoRequestContent from a dict
get_hmail_service_info_request_content_from_dict = GetHmailServiceInfoRequestContent.from_dict(get_hmail_service_info_request_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


