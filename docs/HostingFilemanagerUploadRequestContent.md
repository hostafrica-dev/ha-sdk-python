# HostingFilemanagerUploadRequestContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_id** | **str** | Service ID - must be sent as a string | 
**dir** | **str** | Dir | 
**name** | **str** | Name | 
**content** | **str** | Content | [optional] 
**content_base64** | **str** | Content Base64 | [optional] 

## Example

```python
from ha_sdk_python.models.hosting_filemanager_upload_request_content import HostingFilemanagerUploadRequestContent

# TODO update the JSON string below
json = "{}"
# create an instance of HostingFilemanagerUploadRequestContent from a JSON string
hosting_filemanager_upload_request_content_instance = HostingFilemanagerUploadRequestContent.from_json(json)
# print the JSON string representation of the object
print(HostingFilemanagerUploadRequestContent.to_json())

# convert the object into a dict
hosting_filemanager_upload_request_content_dict = hosting_filemanager_upload_request_content_instance.to_dict()
# create an instance of HostingFilemanagerUploadRequestContent from a dict
hosting_filemanager_upload_request_content_from_dict = HostingFilemanagerUploadRequestContent.from_dict(hosting_filemanager_upload_request_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


