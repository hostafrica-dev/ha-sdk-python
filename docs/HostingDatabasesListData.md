# HostingDatabasesListData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**databases** | [**List[HostingDatabaseEntry]**](HostingDatabaseEntry.md) |  | 

## Example

```python
from ha_sdk_python.models.hosting_databases_list_data import HostingDatabasesListData

# TODO update the JSON string below
json = "{}"
# create an instance of HostingDatabasesListData from a JSON string
hosting_databases_list_data_instance = HostingDatabasesListData.from_json(json)
# print the JSON string representation of the object
print(HostingDatabasesListData.to_json())

# convert the object into a dict
hosting_databases_list_data_dict = hosting_databases_list_data_instance.to_dict()
# create an instance of HostingDatabasesListData from a dict
hosting_databases_list_data_from_dict = HostingDatabasesListData.from_dict(hosting_databases_list_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


