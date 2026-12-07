# HostingFilemanagerListRequestContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_id** | **str** | Service ID - must be sent as a string | 
**path** | **str** | Path | [optional] 
**query** | **str** | Query | [optional] 
**limit** | **int** | Limit | [optional] 
**offset** | **int** | Offset | [optional] 

## Example

```python
from ha_sdk_python.models.hosting_filemanager_list_request_content import HostingFilemanagerListRequestContent

# TODO update the JSON string below
json = "{}"
# create an instance of HostingFilemanagerListRequestContent from a JSON string
hosting_filemanager_list_request_content_instance = HostingFilemanagerListRequestContent.from_json(json)
# print the JSON string representation of the object
print(HostingFilemanagerListRequestContent.to_json())

# convert the object into a dict
hosting_filemanager_list_request_content_dict = hosting_filemanager_list_request_content_instance.to_dict()
# create an instance of HostingFilemanagerListRequestContent from a dict
hosting_filemanager_list_request_content_from_dict = HostingFilemanagerListRequestContent.from_dict(hosting_filemanager_list_request_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


