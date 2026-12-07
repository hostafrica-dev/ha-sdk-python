# HostingSessionUserConfigResponseContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**OperationStatus**](OperationStatus.md) |  | 
**data** | [**HostingSessionUserConfigData**](HostingSessionUserConfigData.md) |  | 

## Example

```python
from ha_sdk_python.models.hosting_session_user_config_response_content import HostingSessionUserConfigResponseContent

# TODO update the JSON string below
json = "{}"
# create an instance of HostingSessionUserConfigResponseContent from a JSON string
hosting_session_user_config_response_content_instance = HostingSessionUserConfigResponseContent.from_json(json)
# print the JSON string representation of the object
print(HostingSessionUserConfigResponseContent.to_json())

# convert the object into a dict
hosting_session_user_config_response_content_dict = hosting_session_user_config_response_content_instance.to_dict()
# create an instance of HostingSessionUserConfigResponseContent from a dict
hosting_session_user_config_response_content_from_dict = HostingSessionUserConfigResponseContent.from_dict(hosting_session_user_config_response_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


