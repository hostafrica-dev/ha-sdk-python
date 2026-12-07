# HostingSiteBackupCreateRequestContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_id** | **str** | Service ID - must be sent as a string | 
**domain** | **str** | Domain | 
**items** | **List[str]** | Items | [optional] 

## Example

```python
from ha_sdk_python.models.hosting_site_backup_create_request_content import HostingSiteBackupCreateRequestContent

# TODO update the JSON string below
json = "{}"
# create an instance of HostingSiteBackupCreateRequestContent from a JSON string
hosting_site_backup_create_request_content_instance = HostingSiteBackupCreateRequestContent.from_json(json)
# print the JSON string representation of the object
print(HostingSiteBackupCreateRequestContent.to_json())

# convert the object into a dict
hosting_site_backup_create_request_content_dict = hosting_site_backup_create_request_content_instance.to_dict()
# create an instance of HostingSiteBackupCreateRequestContent from a dict
hosting_site_backup_create_request_content_from_dict = HostingSiteBackupCreateRequestContent.from_dict(hosting_site_backup_create_request_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


