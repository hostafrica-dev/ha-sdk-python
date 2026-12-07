# HostingPopCreateResponseContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**OperationStatus**](OperationStatus.md) |  | 
**data** | [**HostingToolResultData**](HostingToolResultData.md) |  | 

## Example

```python
from ha_sdk_python.models.hosting_pop_create_response_content import HostingPopCreateResponseContent

# TODO update the JSON string below
json = "{}"
# create an instance of HostingPopCreateResponseContent from a JSON string
hosting_pop_create_response_content_instance = HostingPopCreateResponseContent.from_json(json)
# print the JSON string representation of the object
print(HostingPopCreateResponseContent.to_json())

# convert the object into a dict
hosting_pop_create_response_content_dict = hosting_pop_create_response_content_instance.to_dict()
# create an instance of HostingPopCreateResponseContent from a dict
hosting_pop_create_response_content_from_dict = HostingPopCreateResponseContent.from_dict(hosting_pop_create_response_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


