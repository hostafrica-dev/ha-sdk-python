# HMailAccount

Mailbox / account on an HMailPlus service

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**user_id** | **str** | Mailbox login / user id (usually full email) | [optional] 
**email** | **str** | Primary email address | [optional] 
**display_name** | **str** | Display name | [optional] 
**first_name** | **str** | Given name | [optional] 
**last_name** | **str** | Surname | [optional] 
**quota_mb** | **int** | Mailbox quota in MB | [optional] 
**used_quota_mb** | **int** | Used quota in MB when reported | [optional] 
**enabled** | **bool** | Whether the mailbox is enabled | [optional] 
**language** | **str** | Language code | [optional] 
**timezone** | **str** | Timezone | [optional] 

## Example

```python
from ha_sdk_python.models.h_mail_account import HMailAccount

# TODO update the JSON string below
json = "{}"
# create an instance of HMailAccount from a JSON string
h_mail_account_instance = HMailAccount.from_json(json)
# print the JSON string representation of the object
print(HMailAccount.to_json())

# convert the object into a dict
h_mail_account_dict = h_mail_account_instance.to_dict()
# create an instance of HMailAccount from a dict
h_mail_account_from_dict = HMailAccount.from_dict(h_mail_account_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


