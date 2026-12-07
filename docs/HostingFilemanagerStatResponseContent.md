# HostingFilemanagerStatResponseContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**OperationStatus**](OperationStatus.md) |  | 
**data** | [**HostingFileStatData**](HostingFileStatData.md) |  | 

## Example

```python
from ha_sdk_python.models.hosting_filemanager_stat_response_content import HostingFilemanagerStatResponseContent

# TODO update the JSON string below
json = "{}"
# create an instance of HostingFilemanagerStatResponseContent from a JSON string
hosting_filemanager_stat_response_content_instance = HostingFilemanagerStatResponseContent.from_json(json)
# print the JSON string representation of the object
print(HostingFilemanagerStatResponseContent.to_json())

# convert the object into a dict
hosting_filemanager_stat_response_content_dict = hosting_filemanager_stat_response_content_instance.to_dict()
# create an instance of HostingFilemanagerStatResponseContent from a dict
hosting_filemanager_stat_response_content_from_dict = HostingFilemanagerStatResponseContent.from_dict(hosting_filemanager_stat_response_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


