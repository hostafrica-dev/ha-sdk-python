# UpdateHmailAccountResponseContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**OperationStatus**](OperationStatus.md) |  | 
**data** | [**UpdateHmailAccountData**](UpdateHmailAccountData.md) |  | 

## Example

```python
from ha_sdk_python.models.update_hmail_account_response_content import UpdateHmailAccountResponseContent

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateHmailAccountResponseContent from a JSON string
update_hmail_account_response_content_instance = UpdateHmailAccountResponseContent.from_json(json)
# print the JSON string representation of the object
print(UpdateHmailAccountResponseContent.to_json())

# convert the object into a dict
update_hmail_account_response_content_dict = update_hmail_account_response_content_instance.to_dict()
# create an instance of UpdateHmailAccountResponseContent from a dict
update_hmail_account_response_content_from_dict = UpdateHmailAccountResponseContent.from_dict(update_hmail_account_response_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


