# HostingPopCreateRequestContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_id** | **str** | Service ID - must be sent as a string | 
**domain** | **str** | Domain | 
**user** | **str** | User | 
**quota** | **int** | Quota | [optional] 
**limit** | **int** | Limit | [optional] 

## Example

```python
from ha_sdk_python.models.hosting_pop_create_request_content import HostingPopCreateRequestContent

# TODO update the JSON string below
json = "{}"
# create an instance of HostingPopCreateRequestContent from a JSON string
hosting_pop_create_request_content_instance = HostingPopCreateRequestContent.from_json(json)
# print the JSON string representation of the object
print(HostingPopCreateRequestContent.to_json())

# convert the object into a dict
hosting_pop_create_request_content_dict = hosting_pop_create_request_content_instance.to_dict()
# create an instance of HostingPopCreateRequestContent from a dict
hosting_pop_create_request_content_from_dict = HostingPopCreateRequestContent.from_dict(hosting_pop_create_request_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


