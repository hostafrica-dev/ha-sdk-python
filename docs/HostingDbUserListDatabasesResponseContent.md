# HostingDbUserListDatabasesResponseContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**OperationStatus**](OperationStatus.md) |  | 
**data** | [**HostingDbUserDatabasesListData**](HostingDbUserDatabasesListData.md) |  | 

## Example

```python
from ha_sdk_python.models.hosting_db_user_list_databases_response_content import HostingDbUserListDatabasesResponseContent

# TODO update the JSON string below
json = "{}"
# create an instance of HostingDbUserListDatabasesResponseContent from a JSON string
hosting_db_user_list_databases_response_content_instance = HostingDbUserListDatabasesResponseContent.from_json(json)
# print the JSON string representation of the object
print(HostingDbUserListDatabasesResponseContent.to_json())

# convert the object into a dict
hosting_db_user_list_databases_response_content_dict = hosting_db_user_list_databases_response_content_instance.to_dict()
# create an instance of HostingDbUserListDatabasesResponseContent from a dict
hosting_db_user_list_databases_response_content_from_dict = HostingDbUserListDatabasesResponseContent.from_dict(hosting_db_user_list_databases_response_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


