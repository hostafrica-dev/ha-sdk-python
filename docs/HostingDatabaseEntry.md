# HostingDatabaseEntry


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**database** | **str** |  | 
**size_bytes** | **int** |  | [optional] 
**user_count** | **int** |  | [optional] 
**table_count** | **int** |  | [optional] 
**definer_issues** | **int** |  | [optional] 

## Example

```python
from ha_sdk_python.models.hosting_database_entry import HostingDatabaseEntry

# TODO update the JSON string below
json = "{}"
# create an instance of HostingDatabaseEntry from a JSON string
hosting_database_entry_instance = HostingDatabaseEntry.from_json(json)
# print the JSON string representation of the object
print(HostingDatabaseEntry.to_json())

# convert the object into a dict
hosting_database_entry_dict = hosting_database_entry_instance.to_dict()
# create an instance of HostingDatabaseEntry from a dict
hosting_database_entry_from_dict = HostingDatabaseEntry.from_dict(hosting_database_entry_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


