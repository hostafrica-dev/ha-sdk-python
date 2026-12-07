# HostingFilemanagerMkdirResponseContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**OperationStatus**](OperationStatus.md) |  | 
**data** | [**HostingToolResultData**](HostingToolResultData.md) |  | 

## Example

```python
from ha_sdk_python.models.hosting_filemanager_mkdir_response_content import HostingFilemanagerMkdirResponseContent

# TODO update the JSON string below
json = "{}"
# create an instance of HostingFilemanagerMkdirResponseContent from a JSON string
hosting_filemanager_mkdir_response_content_instance = HostingFilemanagerMkdirResponseContent.from_json(json)
# print the JSON string representation of the object
print(HostingFilemanagerMkdirResponseContent.to_json())

# convert the object into a dict
hosting_filemanager_mkdir_response_content_dict = hosting_filemanager_mkdir_response_content_instance.to_dict()
# create an instance of HostingFilemanagerMkdirResponseContent from a dict
hosting_filemanager_mkdir_response_content_from_dict = HostingFilemanagerMkdirResponseContent.from_dict(hosting_filemanager_mkdir_response_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


