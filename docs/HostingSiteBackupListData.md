# HostingSiteBackupListData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backups** | **List[str]** | List of strings | 

## Example

```python
from ha_sdk_python.models.hosting_site_backup_list_data import HostingSiteBackupListData

# TODO update the JSON string below
json = "{}"
# create an instance of HostingSiteBackupListData from a JSON string
hosting_site_backup_list_data_instance = HostingSiteBackupListData.from_json(json)
# print the JSON string representation of the object
print(HostingSiteBackupListData.to_json())

# convert the object into a dict
hosting_site_backup_list_data_dict = hosting_site_backup_list_data_instance.to_dict()
# create an instance of HostingSiteBackupListData from a dict
hosting_site_backup_list_data_from_dict = HostingSiteBackupListData.from_dict(hosting_site_backup_list_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


