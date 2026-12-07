# HostingResourceUsage

Per-resource usage counter from api_session_user_usage.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**usage** | **int** |  | [optional] 
**limit** | **int** |  | [optional] 
**unlimited** | **bool** |  | [optional] 

## Example

```python
from ha_sdk_python.models.hosting_resource_usage import HostingResourceUsage

# TODO update the JSON string below
json = "{}"
# create an instance of HostingResourceUsage from a JSON string
hosting_resource_usage_instance = HostingResourceUsage.from_json(json)
# print the JSON string representation of the object
print(HostingResourceUsage.to_json())

# convert the object into a dict
hosting_resource_usage_dict = hosting_resource_usage_instance.to_dict()
# create an instance of HostingResourceUsage from a dict
hosting_resource_usage_from_dict = HostingResourceUsage.from_dict(hosting_resource_usage_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


