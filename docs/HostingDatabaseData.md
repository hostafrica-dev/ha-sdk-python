# HostingDatabaseData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**database** | **str** |  | 
**default_charset** | **str** |  | [optional] 
**default_collation** | **str** |  | [optional] 
**size_bytes** | **int** |  | [optional] 
**user_count** | **int** |  | [optional] 
**table_count** | **int** |  | [optional] 
**view_count** | **int** |  | [optional] 
**trigger_count** | **int** |  | [optional] 
**event_count** | **int** |  | [optional] 
**routine_count** | **int** |  | [optional] 
**definer_issues** | **int** |  | [optional] 

## Example

```python
from ha_sdk_python.models.hosting_database_data import HostingDatabaseData

# TODO update the JSON string below
json = "{}"
# create an instance of HostingDatabaseData from a JSON string
hosting_database_data_instance = HostingDatabaseData.from_json(json)
# print the JSON string representation of the object
print(HostingDatabaseData.to_json())

# convert the object into a dict
hosting_database_data_dict = hosting_database_data_instance.to_dict()
# create an instance of HostingDatabaseData from a dict
hosting_database_data_from_dict = HostingDatabaseData.from_dict(hosting_database_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


