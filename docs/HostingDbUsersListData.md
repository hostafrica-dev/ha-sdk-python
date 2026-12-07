# HostingDbUsersListData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**users** | [**List[HostingDbUserEntry]**](HostingDbUserEntry.md) |  | 

## Example

```python
from ha_sdk_python.models.hosting_db_users_list_data import HostingDbUsersListData

# TODO update the JSON string below
json = "{}"
# create an instance of HostingDbUsersListData from a JSON string
hosting_db_users_list_data_instance = HostingDbUsersListData.from_json(json)
# print the JSON string representation of the object
print(HostingDbUsersListData.to_json())

# convert the object into a dict
hosting_db_users_list_data_dict = hosting_db_users_list_data_instance.to_dict()
# create an instance of HostingDbUsersListData from a dict
hosting_db_users_list_data_from_dict = HostingDbUsersListData.from_dict(hosting_db_users_list_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


