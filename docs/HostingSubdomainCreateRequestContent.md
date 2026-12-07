# HostingSubdomainCreateRequestContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_id** | **str** | Service ID - must be sent as a string | 
**domain** | **str** | Domain | 
**subdomain** | **str** | Subdomain | 

## Example

```python
from ha_sdk_python.models.hosting_subdomain_create_request_content import HostingSubdomainCreateRequestContent

# TODO update the JSON string below
json = "{}"
# create an instance of HostingSubdomainCreateRequestContent from a JSON string
hosting_subdomain_create_request_content_instance = HostingSubdomainCreateRequestContent.from_json(json)
# print the JSON string representation of the object
print(HostingSubdomainCreateRequestContent.to_json())

# convert the object into a dict
hosting_subdomain_create_request_content_dict = hosting_subdomain_create_request_content_instance.to_dict()
# create an instance of HostingSubdomainCreateRequestContent from a dict
hosting_subdomain_create_request_content_from_dict = HostingSubdomainCreateRequestContent.from_dict(hosting_subdomain_create_request_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


