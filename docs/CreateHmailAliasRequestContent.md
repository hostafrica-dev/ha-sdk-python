# CreateHmailAliasRequestContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_id** | **str** | Service ID - must be sent as a string | 
**mailbox_user_id** | **str** | Mailbox login / user id that owns the alias | 
**alias** | **str** | Full alias email address | 

## Example

```python
from ha_sdk_python.models.create_hmail_alias_request_content import CreateHmailAliasRequestContent

# TODO update the JSON string below
json = "{}"
# create an instance of CreateHmailAliasRequestContent from a JSON string
create_hmail_alias_request_content_instance = CreateHmailAliasRequestContent.from_json(json)
# print the JSON string representation of the object
print(CreateHmailAliasRequestContent.to_json())

# convert the object into a dict
create_hmail_alias_request_content_dict = create_hmail_alias_request_content_instance.to_dict()
# create an instance of CreateHmailAliasRequestContent from a dict
create_hmail_alias_request_content_from_dict = CreateHmailAliasRequestContent.from_dict(create_hmail_alias_request_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


