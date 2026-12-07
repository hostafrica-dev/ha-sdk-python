# HostingDbUserListForDatabaseResponseContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**OperationStatus**](OperationStatus.md) |  | 
**data** | [**HostingDbUsersForDatabaseListData**](HostingDbUsersForDatabaseListData.md) |  | 

## Example

```python
from ha_sdk_python.models.hosting_db_user_list_for_database_response_content import HostingDbUserListForDatabaseResponseContent

# TODO update the JSON string below
json = "{}"
# create an instance of HostingDbUserListForDatabaseResponseContent from a JSON string
hosting_db_user_list_for_database_response_content_instance = HostingDbUserListForDatabaseResponseContent.from_json(json)
# print the JSON string representation of the object
print(HostingDbUserListForDatabaseResponseContent.to_json())

# convert the object into a dict
hosting_db_user_list_for_database_response_content_dict = hosting_db_user_list_for_database_response_content_instance.to_dict()
# create an instance of HostingDbUserListForDatabaseResponseContent from a dict
hosting_db_user_list_for_database_response_content_from_dict = HostingDbUserListForDatabaseResponseContent.from_dict(hosting_db_user_list_for_database_response_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


