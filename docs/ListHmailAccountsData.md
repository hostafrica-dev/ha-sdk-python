# ListHmailAccountsData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **str** | Status message indicating the result | 
**accounts** | [**List[HMailAccount]**](HMailAccount.md) | Mailboxes on the service | 

## Example

```python
from ha_sdk_python.models.list_hmail_accounts_data import ListHmailAccountsData

# TODO update the JSON string below
json = "{}"
# create an instance of ListHmailAccountsData from a JSON string
list_hmail_accounts_data_instance = ListHmailAccountsData.from_json(json)
# print the JSON string representation of the object
print(ListHmailAccountsData.to_json())

# convert the object into a dict
list_hmail_accounts_data_dict = list_hmail_accounts_data_instance.to_dict()
# create an instance of ListHmailAccountsData from a dict
list_hmail_accounts_data_from_dict = ListHmailAccountsData.from_dict(list_hmail_accounts_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


