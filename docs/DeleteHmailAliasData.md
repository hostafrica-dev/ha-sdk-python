# DeleteHmailAliasData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **str** | Status message indicating the result | 
**alias** | **str** | Deleted alias address | [optional] 
**mailbox_user_id** | **str** | Mailbox user id | [optional] 

## Example

```python
from ha_sdk_python.models.delete_hmail_alias_data import DeleteHmailAliasData

# TODO update the JSON string below
json = "{}"
# create an instance of DeleteHmailAliasData from a JSON string
delete_hmail_alias_data_instance = DeleteHmailAliasData.from_json(json)
# print the JSON string representation of the object
print(DeleteHmailAliasData.to_json())

# convert the object into a dict
delete_hmail_alias_data_dict = delete_hmail_alias_data_instance.to_dict()
# create an instance of DeleteHmailAliasData from a dict
delete_hmail_alias_data_from_dict = DeleteHmailAliasData.from_dict(delete_hmail_alias_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


