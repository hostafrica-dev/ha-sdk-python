# HostingSiteBackupListResponseContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**OperationStatus**](OperationStatus.md) |  | 
**data** | [**HostingSiteBackupListData**](HostingSiteBackupListData.md) |  | 

## Example

```python
from ha_sdk_python.models.hosting_site_backup_list_response_content import HostingSiteBackupListResponseContent

# TODO update the JSON string below
json = "{}"
# create an instance of HostingSiteBackupListResponseContent from a JSON string
hosting_site_backup_list_response_content_instance = HostingSiteBackupListResponseContent.from_json(json)
# print the JSON string representation of the object
print(HostingSiteBackupListResponseContent.to_json())

# convert the object into a dict
hosting_site_backup_list_response_content_dict = hosting_site_backup_list_response_content_instance.to_dict()
# create an instance of HostingSiteBackupListResponseContent from a dict
hosting_site_backup_list_response_content_from_dict = HostingSiteBackupListResponseContent.from_dict(hosting_site_backup_list_response_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


