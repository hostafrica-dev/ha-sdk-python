# HostingFileListData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**canonical_path** | **str** |  | [optional] 
**files** | [**List[HostingFileEntry]**](HostingFileEntry.md) |  | 
**files_matched** | **int** |  | [optional] 
**files_total** | **int** |  | [optional] 
**files_limit** | **int** |  | [optional] 

## Example

```python
from ha_sdk_python.models.hosting_file_list_data import HostingFileListData

# TODO update the JSON string below
json = "{}"
# create an instance of HostingFileListData from a JSON string
hosting_file_list_data_instance = HostingFileListData.from_json(json)
# print the JSON string representation of the object
print(HostingFileListData.to_json())

# convert the object into a dict
hosting_file_list_data_dict = hosting_file_list_data_instance.to_dict()
# create an instance of HostingFileListData from a dict
hosting_file_list_data_from_dict = HostingFileListData.from_dict(hosting_file_list_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


