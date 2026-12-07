# HostingDbUserDatabaseEntry


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**database** | **str** |  | 
**conflicting_hosts** | **bool** |  | [optional] 
**privileges** | **object** |  | [optional] 

## Example

```python
from ha_sdk_python.models.hosting_db_user_database_entry import HostingDbUserDatabaseEntry

# TODO update the JSON string below
json = "{}"
# create an instance of HostingDbUserDatabaseEntry from a JSON string
hosting_db_user_database_entry_instance = HostingDbUserDatabaseEntry.from_json(json)
# print the JSON string representation of the object
print(HostingDbUserDatabaseEntry.to_json())

# convert the object into a dict
hosting_db_user_database_entry_dict = hosting_db_user_database_entry_instance.to_dict()
# create an instance of HostingDbUserDatabaseEntry from a dict
hosting_db_user_database_entry_from_dict = HostingDbUserDatabaseEntry.from_dict(hosting_db_user_database_entry_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


