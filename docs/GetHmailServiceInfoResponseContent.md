# GetHmailServiceInfoResponseContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**OperationStatus**](OperationStatus.md) |  | 
**data** | [**GetHmailServiceInfoData**](GetHmailServiceInfoData.md) |  | 

## Example

```python
from ha_sdk_python.models.get_hmail_service_info_response_content import GetHmailServiceInfoResponseContent

# TODO update the JSON string below
json = "{}"
# create an instance of GetHmailServiceInfoResponseContent from a JSON string
get_hmail_service_info_response_content_instance = GetHmailServiceInfoResponseContent.from_json(json)
# print the JSON string representation of the object
print(GetHmailServiceInfoResponseContent.to_json())

# convert the object into a dict
get_hmail_service_info_response_content_dict = get_hmail_service_info_response_content_instance.to_dict()
# create an instance of GetHmailServiceInfoResponseContent from a dict
get_hmail_service_info_response_content_from_dict = GetHmailServiceInfoResponseContent.from_dict(get_hmail_service_info_response_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


