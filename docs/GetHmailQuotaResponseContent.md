# GetHmailQuotaResponseContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**OperationStatus**](OperationStatus.md) |  | 
**data** | [**GetHmailQuotaData**](GetHmailQuotaData.md) |  | 

## Example

```python
from ha_sdk_python.models.get_hmail_quota_response_content import GetHmailQuotaResponseContent

# TODO update the JSON string below
json = "{}"
# create an instance of GetHmailQuotaResponseContent from a JSON string
get_hmail_quota_response_content_instance = GetHmailQuotaResponseContent.from_json(json)
# print the JSON string representation of the object
print(GetHmailQuotaResponseContent.to_json())

# convert the object into a dict
get_hmail_quota_response_content_dict = get_hmail_quota_response_content_instance.to_dict()
# create an instance of GetHmailQuotaResponseContent from a dict
get_hmail_quota_response_content_from_dict = GetHmailQuotaResponseContent.from_dict(get_hmail_quota_response_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


