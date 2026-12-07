# UpdateHmailAccountRequestContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_id** | **str** | Service ID - must be sent as a string | 
**mailbox_user_id** | **str** | Mailbox login / user id (usually the full email address) | 
**password** | **str** | New password when changing credentials | [optional] 
**first_name** | **str** | Given / first name | [optional] 
**last_name** | **str** | Surname / last name | [optional] 
**display_name** | **str** | Display name | [optional] 
**mail** | **str** | Primary email address | [optional] 
**language** | **str** | Mailbox language | [optional] 
**timezone** | **str** | Mailbox timezone | [optional] 

## Example

```python
from ha_sdk_python.models.update_hmail_account_request_content import UpdateHmailAccountRequestContent

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateHmailAccountRequestContent from a JSON string
update_hmail_account_request_content_instance = UpdateHmailAccountRequestContent.from_json(json)
# print the JSON string representation of the object
print(UpdateHmailAccountRequestContent.to_json())

# convert the object into a dict
update_hmail_account_request_content_dict = update_hmail_account_request_content_instance.to_dict()
# create an instance of UpdateHmailAccountRequestContent from a dict
update_hmail_account_request_content_from_dict = UpdateHmailAccountRequestContent.from_dict(update_hmail_account_request_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


