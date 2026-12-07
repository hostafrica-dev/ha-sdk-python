# HostingSubdomainListResponseContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**OperationStatus**](OperationStatus.md) |  | 
**data** | [**HostingSubdomainListData**](HostingSubdomainListData.md) |  | 

## Example

```python
from ha_sdk_python.models.hosting_subdomain_list_response_content import HostingSubdomainListResponseContent

# TODO update the JSON string below
json = "{}"
# create an instance of HostingSubdomainListResponseContent from a JSON string
hosting_subdomain_list_response_content_instance = HostingSubdomainListResponseContent.from_json(json)
# print the JSON string representation of the object
print(HostingSubdomainListResponseContent.to_json())

# convert the object into a dict
hosting_subdomain_list_response_content_dict = hosting_subdomain_list_response_content_instance.to_dict()
# create an instance of HostingSubdomainListResponseContent from a dict
hosting_subdomain_list_response_content_from_dict = HostingSubdomainListResponseContent.from_dict(hosting_subdomain_list_response_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


