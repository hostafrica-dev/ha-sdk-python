# HostingDbUserDatabasesListData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**databases** | [**List[HostingDbUserDatabaseEntry]**](HostingDbUserDatabaseEntry.md) |  | 

## Example

```python
from ha_sdk_python.models.hosting_db_user_databases_list_data import HostingDbUserDatabasesListData

# TODO update the JSON string below
json = "{}"
# create an instance of HostingDbUserDatabasesListData from a JSON string
hosting_db_user_databases_list_data_instance = HostingDbUserDatabasesListData.from_json(json)
# print the JSON string representation of the object
print(HostingDbUserDatabasesListData.to_json())

# convert the object into a dict
hosting_db_user_databases_list_data_dict = hosting_db_user_databases_list_data_instance.to_dict()
# create an instance of HostingDbUserDatabasesListData from a dict
hosting_db_user_databases_list_data_from_dict = HostingDbUserDatabasesListData.from_dict(hosting_db_user_databases_list_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


