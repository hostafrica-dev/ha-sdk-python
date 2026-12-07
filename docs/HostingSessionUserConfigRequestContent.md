# HostingSessionUserConfigRequestContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_id** | **str** | Service ID - must be sent as a string | 

## Example

```python
from ha_sdk_python.models.hosting_session_user_config_request_content import HostingSessionUserConfigRequestContent

# TODO update the JSON string below
json = "{}"
# create an instance of HostingSessionUserConfigRequestContent from a JSON string
hosting_session_user_config_request_content_instance = HostingSessionUserConfigRequestContent.from_json(json)
# print the JSON string representation of the object
print(HostingSessionUserConfigRequestContent.to_json())

# convert the object into a dict
hosting_session_user_config_request_content_dict = hosting_session_user_config_request_content_instance.to_dict()
# create an instance of HostingSessionUserConfigRequestContent from a dict
hosting_session_user_config_request_content_from_dict = HostingSessionUserConfigRequestContent.from_dict(hosting_session_user_config_request_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


