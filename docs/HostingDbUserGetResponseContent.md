# HostingDbUserGetResponseContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**OperationStatus**](OperationStatus.md) |  | 
**data** | [**HostingDbUserData**](HostingDbUserData.md) |  | 

## Example

```python
from ha_sdk_python.models.hosting_db_user_get_response_content import HostingDbUserGetResponseContent

# TODO update the JSON string below
json = "{}"
# create an instance of HostingDbUserGetResponseContent from a JSON string
hosting_db_user_get_response_content_instance = HostingDbUserGetResponseContent.from_json(json)
# print the JSON string representation of the object
print(HostingDbUserGetResponseContent.to_json())

# convert the object into a dict
hosting_db_user_get_response_content_dict = hosting_db_user_get_response_content_instance.to_dict()
# create an instance of HostingDbUserGetResponseContent from a dict
hosting_db_user_get_response_content_from_dict = HostingDbUserGetResponseContent.from_dict(hosting_db_user_get_response_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


