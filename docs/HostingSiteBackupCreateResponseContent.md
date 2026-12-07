# HostingSiteBackupCreateResponseContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**OperationStatus**](OperationStatus.md) |  | 
**data** | [**HostingToolResultData**](HostingToolResultData.md) |  | 

## Example

```python
from ha_sdk_python.models.hosting_site_backup_create_response_content import HostingSiteBackupCreateResponseContent

# TODO update the JSON string below
json = "{}"
# create an instance of HostingSiteBackupCreateResponseContent from a JSON string
hosting_site_backup_create_response_content_instance = HostingSiteBackupCreateResponseContent.from_json(json)
# print the JSON string representation of the object
print(HostingSiteBackupCreateResponseContent.to_json())

# convert the object into a dict
hosting_site_backup_create_response_content_dict = hosting_site_backup_create_response_content_instance.to_dict()
# create an instance of HostingSiteBackupCreateResponseContent from a dict
hosting_site_backup_create_response_content_from_dict = HostingSiteBackupCreateResponseContent.from_dict(hosting_site_backup_create_response_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


