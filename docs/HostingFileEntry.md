# HostingFileEntry


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**entry_type** | **str** | Entry kind from DirectAdmin filemanager (e.g. file, dir) | [optional] 
**symlink** | **bool** |  | [optional] 
**symlink_resolved** | **str** |  | [optional] 
**size_bytes** | **int** |  | [optional] 
**size_on_disk_bytes** | **int** |  | [optional] 
**mode** | **str** |  | [optional] 
**user** | **str** |  | [optional] 
**modify_time** | **str** |  | [optional] 

## Example

```python
from ha_sdk_python.models.hosting_file_entry import HostingFileEntry

# TODO update the JSON string below
json = "{}"
# create an instance of HostingFileEntry from a JSON string
hosting_file_entry_instance = HostingFileEntry.from_json(json)
# print the JSON string representation of the object
print(HostingFileEntry.to_json())

# convert the object into a dict
hosting_file_entry_dict = hosting_file_entry_instance.to_dict()
# create an instance of HostingFileEntry from a dict
hosting_file_entry_from_dict = HostingFileEntry.from_dict(hosting_file_entry_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


