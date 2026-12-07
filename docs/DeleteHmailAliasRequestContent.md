# DeleteHmailAliasRequestContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_id** | **str** | Service ID - must be sent as a string | 
**mailbox_user_id** | **str** | Mailbox login / user id that owns the alias | 
**alias** | **str** | Full alias email address to remove | 

## Example

```python
from ha_sdk_python.models.delete_hmail_alias_request_content import DeleteHmailAliasRequestContent

# TODO update the JSON string below
json = "{}"
# create an instance of DeleteHmailAliasRequestContent from a JSON string
delete_hmail_alias_request_content_instance = DeleteHmailAliasRequestContent.from_json(json)
# print the JSON string representation of the object
print(DeleteHmailAliasRequestContent.to_json())

# convert the object into a dict
delete_hmail_alias_request_content_dict = delete_hmail_alias_request_content_instance.to_dict()
# create an instance of DeleteHmailAliasRequestContent from a dict
delete_hmail_alias_request_content_from_dict = DeleteHmailAliasRequestContent.from_dict(delete_hmail_alias_request_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


