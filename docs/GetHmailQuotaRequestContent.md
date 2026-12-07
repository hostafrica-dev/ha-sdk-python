# GetHmailQuotaRequestContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_id** | **str** | Service ID - must be sent as a string | 

## Example

```python
from ha_sdk_python.models.get_hmail_quota_request_content import GetHmailQuotaRequestContent

# TODO update the JSON string below
json = "{}"
# create an instance of GetHmailQuotaRequestContent from a JSON string
get_hmail_quota_request_content_instance = GetHmailQuotaRequestContent.from_json(json)
# print the JSON string representation of the object
print(GetHmailQuotaRequestContent.to_json())

# convert the object into a dict
get_hmail_quota_request_content_dict = get_hmail_quota_request_content_instance.to_dict()
# create an instance of GetHmailQuotaRequestContent from a dict
get_hmail_quota_request_content_from_dict = GetHmailQuotaRequestContent.from_dict(get_hmail_quota_request_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


