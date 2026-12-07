# HostingEmailListData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**accounts** | [**List[HostingEmailAccount]**](HostingEmailAccount.md) |  | 

## Example

```python
from ha_sdk_python.models.hosting_email_list_data import HostingEmailListData

# TODO update the JSON string below
json = "{}"
# create an instance of HostingEmailListData from a JSON string
hosting_email_list_data_instance = HostingEmailListData.from_json(json)
# print the JSON string representation of the object
print(HostingEmailListData.to_json())

# convert the object into a dict
hosting_email_list_data_dict = hosting_email_list_data_instance.to_dict()
# create an instance of HostingEmailListData from a dict
hosting_email_list_data_from_dict = HostingEmailListData.from_dict(hosting_email_list_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


