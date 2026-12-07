# HostingFilemanagerStatRequestContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_id** | **str** | Service ID - must be sent as a string | 
**path** | **str** | Path | 

## Example

```python
from ha_sdk_python.models.hosting_filemanager_stat_request_content import HostingFilemanagerStatRequestContent

# TODO update the JSON string below
json = "{}"
# create an instance of HostingFilemanagerStatRequestContent from a JSON string
hosting_filemanager_stat_request_content_instance = HostingFilemanagerStatRequestContent.from_json(json)
# print the JSON string representation of the object
print(HostingFilemanagerStatRequestContent.to_json())

# convert the object into a dict
hosting_filemanager_stat_request_content_dict = hosting_filemanager_stat_request_content_instance.to_dict()
# create an instance of HostingFilemanagerStatRequestContent from a dict
hosting_filemanager_stat_request_content_from_dict = HostingFilemanagerStatRequestContent.from_dict(hosting_filemanager_stat_request_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


