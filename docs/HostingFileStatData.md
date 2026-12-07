# HostingFileStatData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**canonical_path** | **str** |  | [optional] 
**info** | [**HostingFileEntry**](HostingFileEntry.md) |  | [optional] 

## Example

```python
from ha_sdk_python.models.hosting_file_stat_data import HostingFileStatData

# TODO update the JSON string below
json = "{}"
# create an instance of HostingFileStatData from a JSON string
hosting_file_stat_data_instance = HostingFileStatData.from_json(json)
# print the JSON string representation of the object
print(HostingFileStatData.to_json())

# convert the object into a dict
hosting_file_stat_data_dict = hosting_file_stat_data_instance.to_dict()
# create an instance of HostingFileStatData from a dict
hosting_file_stat_data_from_dict = HostingFileStatData.from_dict(hosting_file_stat_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


