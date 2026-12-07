# HostingFilemanagerDownloadRequestContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_id** | **str** | Service ID - must be sent as a string | 
**path** | **str** | Path | 
**tail_lines** | **int** | Tail Lines | [optional] 

## Example

```python
from ha_sdk_python.models.hosting_filemanager_download_request_content import HostingFilemanagerDownloadRequestContent

# TODO update the JSON string below
json = "{}"
# create an instance of HostingFilemanagerDownloadRequestContent from a JSON string
hosting_filemanager_download_request_content_instance = HostingFilemanagerDownloadRequestContent.from_json(json)
# print the JSON string representation of the object
print(HostingFilemanagerDownloadRequestContent.to_json())

# convert the object into a dict
hosting_filemanager_download_request_content_dict = hosting_filemanager_download_request_content_instance.to_dict()
# create an instance of HostingFilemanagerDownloadRequestContent from a dict
hosting_filemanager_download_request_content_from_dict = HostingFilemanagerDownloadRequestContent.from_dict(hosting_filemanager_download_request_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


