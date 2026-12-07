# HostingSubdomainListRequestContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_id** | **str** | Service ID - must be sent as a string | 
**domain** | **str** | Domain | 

## Example

```python
from ha_sdk_python.models.hosting_subdomain_list_request_content import HostingSubdomainListRequestContent

# TODO update the JSON string below
json = "{}"
# create an instance of HostingSubdomainListRequestContent from a JSON string
hosting_subdomain_list_request_content_instance = HostingSubdomainListRequestContent.from_json(json)
# print the JSON string representation of the object
print(HostingSubdomainListRequestContent.to_json())

# convert the object into a dict
hosting_subdomain_list_request_content_dict = hosting_subdomain_list_request_content_instance.to_dict()
# create an instance of HostingSubdomainListRequestContent from a dict
hosting_subdomain_list_request_content_from_dict = HostingSubdomainListRequestContent.from_dict(hosting_subdomain_list_request_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


