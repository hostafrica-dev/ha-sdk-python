# HostingSubdomainListData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**subdomains** | **List[str]** | List of strings | 

## Example

```python
from ha_sdk_python.models.hosting_subdomain_list_data import HostingSubdomainListData

# TODO update the JSON string below
json = "{}"
# create an instance of HostingSubdomainListData from a JSON string
hosting_subdomain_list_data_instance = HostingSubdomainListData.from_json(json)
# print the JSON string representation of the object
print(HostingSubdomainListData.to_json())

# convert the object into a dict
hosting_subdomain_list_data_dict = hosting_subdomain_list_data_instance.to_dict()
# create an instance of HostingSubdomainListData from a dict
hosting_subdomain_list_data_from_dict = HostingSubdomainListData.from_dict(hosting_subdomain_list_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


