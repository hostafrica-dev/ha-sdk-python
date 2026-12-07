# HostingSubdomainCreateResponseContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**OperationStatus**](OperationStatus.md) |  | 
**data** | [**HostingToolResultData**](HostingToolResultData.md) |  | 

## Example

```python
from ha_sdk_python.models.hosting_subdomain_create_response_content import HostingSubdomainCreateResponseContent

# TODO update the JSON string below
json = "{}"
# create an instance of HostingSubdomainCreateResponseContent from a JSON string
hosting_subdomain_create_response_content_instance = HostingSubdomainCreateResponseContent.from_json(json)
# print the JSON string representation of the object
print(HostingSubdomainCreateResponseContent.to_json())

# convert the object into a dict
hosting_subdomain_create_response_content_dict = hosting_subdomain_create_response_content_instance.to_dict()
# create an instance of HostingSubdomainCreateResponseContent from a dict
hosting_subdomain_create_response_content_from_dict = HostingSubdomainCreateResponseContent.from_dict(hosting_subdomain_create_response_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


