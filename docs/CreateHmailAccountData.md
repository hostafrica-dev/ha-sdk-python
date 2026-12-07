# CreateHmailAccountData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **str** | Status message indicating the result | 
**mail** | **str** | Created mailbox login / email | [optional] 
**quota_remaining** | **int** | Remaining account quota slots when reported | [optional] 

## Example

```python
from ha_sdk_python.models.create_hmail_account_data import CreateHmailAccountData

# TODO update the JSON string below
json = "{}"
# create an instance of CreateHmailAccountData from a JSON string
create_hmail_account_data_instance = CreateHmailAccountData.from_json(json)
# print the JSON string representation of the object
print(CreateHmailAccountData.to_json())

# convert the object into a dict
create_hmail_account_data_dict = create_hmail_account_data_instance.to_dict()
# create an instance of CreateHmailAccountData from a dict
create_hmail_account_data_from_dict = CreateHmailAccountData.from_dict(create_hmail_account_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


