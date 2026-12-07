# HostingSessionStateData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**new_messages** | **int** |  | [optional] 
**new_tickets** | **int** |  | [optional] 
**effective_username** | **str** |  | [optional] 
**selected_domain** | **str** |  | [optional] 
**skin_version** | **str** |  | [optional] 
**system_package_updates** | **int** |  | [optional] 
**plugin_updates** | **int** |  | [optional] 
**is_update_available** | **bool** |  | [optional] 
**license_expired** | **bool** |  | [optional] 

## Example

```python
from ha_sdk_python.models.hosting_session_state_data import HostingSessionStateData

# TODO update the JSON string below
json = "{}"
# create an instance of HostingSessionStateData from a JSON string
hosting_session_state_data_instance = HostingSessionStateData.from_json(json)
# print the JSON string representation of the object
print(HostingSessionStateData.to_json())

# convert the object into a dict
hosting_session_state_data_dict = hosting_session_state_data_instance.to_dict()
# create an instance of HostingSessionStateData from a dict
hosting_session_state_data_from_dict = HostingSessionStateData.from_dict(hosting_session_state_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


