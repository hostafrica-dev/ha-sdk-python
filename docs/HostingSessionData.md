# HostingSessionData

Session info from api_session (experimental; nested blobs kept as Document).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**effective_username** | **str** |  | [optional] 
**effective_role** | **str** |  | [optional] 
**home_dir** | **str** |  | [optional] 
**selected_domain** | **str** |  | [optional] 
**demo** | **bool** |  | [optional] 
**tickets_enabled** | **bool** |  | [optional] 
**allowed_commands** | **List[str]** | List of strings | [optional] 
**config_features** | **object** |  | [optional] 
**directadmin_config** | **object** |  | [optional] 

## Example

```python
from ha_sdk_python.models.hosting_session_data import HostingSessionData

# TODO update the JSON string below
json = "{}"
# create an instance of HostingSessionData from a JSON string
hosting_session_data_instance = HostingSessionData.from_json(json)
# print the JSON string representation of the object
print(HostingSessionData.to_json())

# convert the object into a dict
hosting_session_data_dict = hosting_session_data_instance.to_dict()
# create an instance of HostingSessionData from a dict
hosting_session_data_from_dict = HostingSessionData.from_dict(hosting_session_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


