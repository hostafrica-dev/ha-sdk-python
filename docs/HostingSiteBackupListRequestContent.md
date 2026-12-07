# HostingSiteBackupListRequestContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_id** | **str** | Service ID - must be sent as a string | 
**domain** | **str** | Domain | 

## Example

```python
from ha_sdk_python.models.hosting_site_backup_list_request_content import HostingSiteBackupListRequestContent

# TODO update the JSON string below
json = "{}"
# create an instance of HostingSiteBackupListRequestContent from a JSON string
hosting_site_backup_list_request_content_instance = HostingSiteBackupListRequestContent.from_json(json)
# print the JSON string representation of the object
print(HostingSiteBackupListRequestContent.to_json())

# convert the object into a dict
hosting_site_backup_list_request_content_dict = hosting_site_backup_list_request_content_instance.to_dict()
# create an instance of HostingSiteBackupListRequestContent from a dict
hosting_site_backup_list_request_content_from_dict = HostingSiteBackupListRequestContent.from_dict(hosting_site_backup_list_request_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


