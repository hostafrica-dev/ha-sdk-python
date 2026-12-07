# HostingFilemanagerDownloadResponseContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**OperationStatus**](OperationStatus.md) |  | 
**data** | [**HostingToolResultData**](HostingToolResultData.md) |  | 

## Example

```python
from ha_sdk_python.models.hosting_filemanager_download_response_content import HostingFilemanagerDownloadResponseContent

# TODO update the JSON string below
json = "{}"
# create an instance of HostingFilemanagerDownloadResponseContent from a JSON string
hosting_filemanager_download_response_content_instance = HostingFilemanagerDownloadResponseContent.from_json(json)
# print the JSON string representation of the object
print(HostingFilemanagerDownloadResponseContent.to_json())

# convert the object into a dict
hosting_filemanager_download_response_content_dict = hosting_filemanager_download_response_content_instance.to_dict()
# create an instance of HostingFilemanagerDownloadResponseContent from a dict
hosting_filemanager_download_response_content_from_dict = HostingFilemanagerDownloadResponseContent.from_dict(hosting_filemanager_download_response_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


