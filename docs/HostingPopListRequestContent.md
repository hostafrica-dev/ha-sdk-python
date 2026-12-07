# HostingPopListRequestContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_id** | **str** | Service ID - must be sent as a string | 
**domain** | **str** | Domain | 
**full** | **bool** | Full | [optional] 

## Example

```python
from ha_sdk_python.models.hosting_pop_list_request_content import HostingPopListRequestContent

# TODO update the JSON string below
json = "{}"
# create an instance of HostingPopListRequestContent from a JSON string
hosting_pop_list_request_content_instance = HostingPopListRequestContent.from_json(json)
# print the JSON string representation of the object
print(HostingPopListRequestContent.to_json())

# convert the object into a dict
hosting_pop_list_request_content_dict = hosting_pop_list_request_content_instance.to_dict()
# create an instance of HostingPopListRequestContent from a dict
hosting_pop_list_request_content_from_dict = HostingPopListRequestContent.from_dict(hosting_pop_list_request_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


