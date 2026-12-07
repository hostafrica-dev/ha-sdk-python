# CreateHmailAccountResponseContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**OperationStatus**](OperationStatus.md) |  | 
**data** | [**CreateHmailAccountData**](CreateHmailAccountData.md) |  | 

## Example

```python
from ha_sdk_python.models.create_hmail_account_response_content import CreateHmailAccountResponseContent

# TODO update the JSON string below
json = "{}"
# create an instance of CreateHmailAccountResponseContent from a JSON string
create_hmail_account_response_content_instance = CreateHmailAccountResponseContent.from_json(json)
# print the JSON string representation of the object
print(CreateHmailAccountResponseContent.to_json())

# convert the object into a dict
create_hmail_account_response_content_dict = create_hmail_account_response_content_instance.to_dict()
# create an instance of CreateHmailAccountResponseContent from a dict
create_hmail_account_response_content_from_dict = CreateHmailAccountResponseContent.from_dict(create_hmail_account_response_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


