# UpdateHmailAccountData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **str** | Status message indicating the result | 
**mailbox_user_id** | **str** | Updated mailbox user id | [optional] 

## Example

```python
from ha_sdk_python.models.update_hmail_account_data import UpdateHmailAccountData

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateHmailAccountData from a JSON string
update_hmail_account_data_instance = UpdateHmailAccountData.from_json(json)
# print the JSON string representation of the object
print(UpdateHmailAccountData.to_json())

# convert the object into a dict
update_hmail_account_data_dict = update_hmail_account_data_instance.to_dict()
# create an instance of UpdateHmailAccountData from a dict
update_hmail_account_data_from_dict = UpdateHmailAccountData.from_dict(update_hmail_account_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


