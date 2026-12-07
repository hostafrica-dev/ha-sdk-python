# HostingDbUserListResponseContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**OperationStatus**](OperationStatus.md) |  | 
**data** | [**HostingDbUsersListData**](HostingDbUsersListData.md) |  | 

## Example

```python
from ha_sdk_python.models.hosting_db_user_list_response_content import HostingDbUserListResponseContent

# TODO update the JSON string below
json = "{}"
# create an instance of HostingDbUserListResponseContent from a JSON string
hosting_db_user_list_response_content_instance = HostingDbUserListResponseContent.from_json(json)
# print the JSON string representation of the object
print(HostingDbUserListResponseContent.to_json())

# convert the object into a dict
hosting_db_user_list_response_content_dict = hosting_db_user_list_response_content_instance.to_dict()
# create an instance of HostingDbUserListResponseContent from a dict
hosting_db_user_list_response_content_from_dict = HostingDbUserListResponseContent.from_dict(hosting_db_user_list_response_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


