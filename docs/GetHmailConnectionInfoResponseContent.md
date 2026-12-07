# GetHmailConnectionInfoResponseContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**OperationStatus**](OperationStatus.md) |  | 
**data** | [**GetHmailConnectionInfoData**](GetHmailConnectionInfoData.md) |  | 

## Example

```python
from ha_sdk_python.models.get_hmail_connection_info_response_content import GetHmailConnectionInfoResponseContent

# TODO update the JSON string below
json = "{}"
# create an instance of GetHmailConnectionInfoResponseContent from a JSON string
get_hmail_connection_info_response_content_instance = GetHmailConnectionInfoResponseContent.from_json(json)
# print the JSON string representation of the object
print(GetHmailConnectionInfoResponseContent.to_json())

# convert the object into a dict
get_hmail_connection_info_response_content_dict = get_hmail_connection_info_response_content_instance.to_dict()
# create an instance of GetHmailConnectionInfoResponseContent from a dict
get_hmail_connection_info_response_content_from_dict = GetHmailConnectionInfoResponseContent.from_dict(get_hmail_connection_info_response_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


