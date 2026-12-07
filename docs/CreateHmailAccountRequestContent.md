# CreateHmailAccountRequestContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_id** | **str** | Service ID - must be sent as a string | 
**mail** | **str** | Mailbox address (full email preferred; local part is expanded using the service domain) | 
**password** | **str** | Mailbox password | 
**name** | **str** | Login name; defaults to mail when omitted. Must be the full email when set. | [optional] 
**first_name** | **str** | Given / first name. Required by the mailbox provider. | 
**last_name** | **str** | Surname / last name. Required by the mailbox provider. | 
**display_name** | **str** | Display name; derived from first/last when omitted | [optional] 
**language** | **str** | Mailbox language (e.g. en_US) | [optional] 
**timezone** | **str** | Mailbox timezone (e.g. UTC or Africa/Johannesburg) | [optional] 

## Example

```python
from ha_sdk_python.models.create_hmail_account_request_content import CreateHmailAccountRequestContent

# TODO update the JSON string below
json = "{}"
# create an instance of CreateHmailAccountRequestContent from a JSON string
create_hmail_account_request_content_instance = CreateHmailAccountRequestContent.from_json(json)
# print the JSON string representation of the object
print(CreateHmailAccountRequestContent.to_json())

# convert the object into a dict
create_hmail_account_request_content_dict = create_hmail_account_request_content_instance.to_dict()
# create an instance of CreateHmailAccountRequestContent from a dict
create_hmail_account_request_content_from_dict = CreateHmailAccountRequestContent.from_dict(create_hmail_account_request_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


