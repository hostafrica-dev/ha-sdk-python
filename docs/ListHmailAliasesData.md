# ListHmailAliasesData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **str** | Status message indicating the result | 
**aliases** | [**List[HMailAlias]**](HMailAlias.md) | Aliases on the service | 

## Example

```python
from ha_sdk_python.models.list_hmail_aliases_data import ListHmailAliasesData

# TODO update the JSON string below
json = "{}"
# create an instance of ListHmailAliasesData from a JSON string
list_hmail_aliases_data_instance = ListHmailAliasesData.from_json(json)
# print the JSON string representation of the object
print(ListHmailAliasesData.to_json())

# convert the object into a dict
list_hmail_aliases_data_dict = list_hmail_aliases_data_instance.to_dict()
# create an instance of ListHmailAliasesData from a dict
list_hmail_aliases_data_from_dict = ListHmailAliasesData.from_dict(list_hmail_aliases_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


