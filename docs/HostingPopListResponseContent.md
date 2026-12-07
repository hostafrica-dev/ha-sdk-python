# HostingPopListResponseContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**OperationStatus**](OperationStatus.md) |  | 
**data** | [**HostingEmailListData**](HostingEmailListData.md) |  | 

## Example

```python
from ha_sdk_python.models.hosting_pop_list_response_content import HostingPopListResponseContent

# TODO update the JSON string below
json = "{}"
# create an instance of HostingPopListResponseContent from a JSON string
hosting_pop_list_response_content_instance = HostingPopListResponseContent.from_json(json)
# print the JSON string representation of the object
print(HostingPopListResponseContent.to_json())

# convert the object into a dict
hosting_pop_list_response_content_dict = hosting_pop_list_response_content_instance.to_dict()
# create an instance of HostingPopListResponseContent from a dict
hosting_pop_list_response_content_from_dict = HostingPopListResponseContent.from_dict(hosting_pop_list_response_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


