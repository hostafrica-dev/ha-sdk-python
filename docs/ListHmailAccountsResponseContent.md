# ListHmailAccountsResponseContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**OperationStatus**](OperationStatus.md) |  | 
**data** | [**ListHmailAccountsData**](ListHmailAccountsData.md) |  | 

## Example

```python
from ha_sdk_python.models.list_hmail_accounts_response_content import ListHmailAccountsResponseContent

# TODO update the JSON string below
json = "{}"
# create an instance of ListHmailAccountsResponseContent from a JSON string
list_hmail_accounts_response_content_instance = ListHmailAccountsResponseContent.from_json(json)
# print the JSON string representation of the object
print(ListHmailAccountsResponseContent.to_json())

# convert the object into a dict
list_hmail_accounts_response_content_dict = list_hmail_accounts_response_content_instance.to_dict()
# create an instance of ListHmailAccountsResponseContent from a dict
list_hmail_accounts_response_content_from_dict = ListHmailAccountsResponseContent.from_dict(list_hmail_accounts_response_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


