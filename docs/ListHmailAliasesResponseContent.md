# ListHmailAliasesResponseContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**OperationStatus**](OperationStatus.md) |  | 
**data** | [**ListHmailAliasesData**](ListHmailAliasesData.md) |  | 

## Example

```python
from ha_sdk_python.models.list_hmail_aliases_response_content import ListHmailAliasesResponseContent

# TODO update the JSON string below
json = "{}"
# create an instance of ListHmailAliasesResponseContent from a JSON string
list_hmail_aliases_response_content_instance = ListHmailAliasesResponseContent.from_json(json)
# print the JSON string representation of the object
print(ListHmailAliasesResponseContent.to_json())

# convert the object into a dict
list_hmail_aliases_response_content_dict = list_hmail_aliases_response_content_instance.to_dict()
# create an instance of ListHmailAliasesResponseContent from a dict
list_hmail_aliases_response_content_from_dict = ListHmailAliasesResponseContent.from_dict(list_hmail_aliases_response_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


