# CreateHmailAliasResponseContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**OperationStatus**](OperationStatus.md) |  | 
**data** | [**CreateHmailAliasData**](CreateHmailAliasData.md) |  | 

## Example

```python
from ha_sdk_python.models.create_hmail_alias_response_content import CreateHmailAliasResponseContent

# TODO update the JSON string below
json = "{}"
# create an instance of CreateHmailAliasResponseContent from a JSON string
create_hmail_alias_response_content_instance = CreateHmailAliasResponseContent.from_json(json)
# print the JSON string representation of the object
print(CreateHmailAliasResponseContent.to_json())

# convert the object into a dict
create_hmail_alias_response_content_dict = create_hmail_alias_response_content_instance.to_dict()
# create an instance of CreateHmailAliasResponseContent from a dict
create_hmail_alias_response_content_from_dict = CreateHmailAliasResponseContent.from_dict(create_hmail_alias_response_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


