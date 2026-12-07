# HostingDbUserEntry


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dbuser** | **str** |  | 
**host_patterns** | **List[str]** | List of strings | [optional] 

## Example

```python
from ha_sdk_python.models.hosting_db_user_entry import HostingDbUserEntry

# TODO update the JSON string below
json = "{}"
# create an instance of HostingDbUserEntry from a JSON string
hosting_db_user_entry_instance = HostingDbUserEntry.from_json(json)
# print the JSON string representation of the object
print(HostingDbUserEntry.to_json())

# convert the object into a dict
hosting_db_user_entry_dict = hosting_db_user_entry_instance.to_dict()
# create an instance of HostingDbUserEntry from a dict
hosting_db_user_entry_from_dict = HostingDbUserEntry.from_dict(hosting_db_user_entry_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


