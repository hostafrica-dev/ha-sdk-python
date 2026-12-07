# HostingDbUserForDatabaseEntry


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dbuser** | **str** |  | 
**host_patterns** | **List[str]** | List of strings | [optional] 
**conflicting_hosts** | **bool** |  | [optional] 
**privileges** | **object** |  | [optional] 

## Example

```python
from ha_sdk_python.models.hosting_db_user_for_database_entry import HostingDbUserForDatabaseEntry

# TODO update the JSON string below
json = "{}"
# create an instance of HostingDbUserForDatabaseEntry from a JSON string
hosting_db_user_for_database_entry_instance = HostingDbUserForDatabaseEntry.from_json(json)
# print the JSON string representation of the object
print(HostingDbUserForDatabaseEntry.to_json())

# convert the object into a dict
hosting_db_user_for_database_entry_dict = hosting_db_user_for_database_entry_instance.to_dict()
# create an instance of HostingDbUserForDatabaseEntry from a dict
hosting_db_user_for_database_entry_from_dict = HostingDbUserForDatabaseEntry.from_dict(hosting_db_user_for_database_entry_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


