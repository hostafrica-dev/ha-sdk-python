# DeleteHmailAliasResponseContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**OperationStatus**](OperationStatus.md) |  | 
**data** | [**DeleteHmailAliasData**](DeleteHmailAliasData.md) |  | 

## Example

```python
from ha_sdk_python.models.delete_hmail_alias_response_content import DeleteHmailAliasResponseContent

# TODO update the JSON string below
json = "{}"
# create an instance of DeleteHmailAliasResponseContent from a JSON string
delete_hmail_alias_response_content_instance = DeleteHmailAliasResponseContent.from_json(json)
# print the JSON string representation of the object
print(DeleteHmailAliasResponseContent.to_json())

# convert the object into a dict
delete_hmail_alias_response_content_dict = delete_hmail_alias_response_content_instance.to_dict()
# create an instance of DeleteHmailAliasResponseContent from a dict
delete_hmail_alias_response_content_from_dict = DeleteHmailAliasResponseContent.from_dict(delete_hmail_alias_response_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


