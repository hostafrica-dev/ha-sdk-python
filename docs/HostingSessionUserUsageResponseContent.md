# HostingSessionUserUsageResponseContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**OperationStatus**](OperationStatus.md) |  | 
**data** | [**HostingSessionUserUsageData**](HostingSessionUserUsageData.md) |  | 

## Example

```python
from ha_sdk_python.models.hosting_session_user_usage_response_content import HostingSessionUserUsageResponseContent

# TODO update the JSON string below
json = "{}"
# create an instance of HostingSessionUserUsageResponseContent from a JSON string
hosting_session_user_usage_response_content_instance = HostingSessionUserUsageResponseContent.from_json(json)
# print the JSON string representation of the object
print(HostingSessionUserUsageResponseContent.to_json())

# convert the object into a dict
hosting_session_user_usage_response_content_dict = hosting_session_user_usage_response_content_instance.to_dict()
# create an instance of HostingSessionUserUsageResponseContent from a dict
hosting_session_user_usage_response_content_from_dict = HostingSessionUserUsageResponseContent.from_dict(hosting_session_user_usage_response_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


