# HostingToolResultData

Opaque bridge envelope for Hosting mutations / unaudited reads.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**result** | **object** | Upstream DirectAdmin / MCP JSON payload | [optional] 

## Example

```python
from ha_sdk_python.models.hosting_tool_result_data import HostingToolResultData

# TODO update the JSON string below
json = "{}"
# create an instance of HostingToolResultData from a JSON string
hosting_tool_result_data_instance = HostingToolResultData.from_json(json)
# print the JSON string representation of the object
print(HostingToolResultData.to_json())

# convert the object into a dict
hosting_tool_result_data_dict = hosting_tool_result_data_instance.to_dict()
# create an instance of HostingToolResultData from a dict
hosting_tool_result_data_from_dict = HostingToolResultData.from_dict(hosting_tool_result_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


