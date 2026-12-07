# CreateHmailAliasData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **str** | Status message indicating the result | 
**alias** | **str** | Created alias address | [optional] 
**mailbox_user_id** | **str** | Mailbox user id | [optional] 
**quota_remaining** | **int** | Remaining alias quota slots when reported | [optional] 

## Example

```python
from ha_sdk_python.models.create_hmail_alias_data import CreateHmailAliasData

# TODO update the JSON string below
json = "{}"
# create an instance of CreateHmailAliasData from a JSON string
create_hmail_alias_data_instance = CreateHmailAliasData.from_json(json)
# print the JSON string representation of the object
print(CreateHmailAliasData.to_json())

# convert the object into a dict
create_hmail_alias_data_dict = create_hmail_alias_data_instance.to_dict()
# create an instance of CreateHmailAliasData from a dict
create_hmail_alias_data_from_dict = CreateHmailAliasData.from_dict(create_hmail_alias_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


