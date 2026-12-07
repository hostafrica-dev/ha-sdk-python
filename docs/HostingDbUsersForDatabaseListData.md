# HostingDbUsersForDatabaseListData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**users** | [**List[HostingDbUserForDatabaseEntry]**](HostingDbUserForDatabaseEntry.md) |  | 

## Example

```python
from ha_sdk_python.models.hosting_db_users_for_database_list_data import HostingDbUsersForDatabaseListData

# TODO update the JSON string below
json = "{}"
# create an instance of HostingDbUsersForDatabaseListData from a JSON string
hosting_db_users_for_database_list_data_instance = HostingDbUsersForDatabaseListData.from_json(json)
# print the JSON string representation of the object
print(HostingDbUsersForDatabaseListData.to_json())

# convert the object into a dict
hosting_db_users_for_database_list_data_dict = hosting_db_users_for_database_list_data_instance.to_dict()
# create an instance of HostingDbUsersForDatabaseListData from a dict
hosting_db_users_for_database_list_data_from_dict = HostingDbUsersForDatabaseListData.from_dict(hosting_db_users_for_database_list_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


