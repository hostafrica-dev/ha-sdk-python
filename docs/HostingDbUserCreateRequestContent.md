# HostingDbUserCreateRequestContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_id** | **str** | Service ID - must be sent as a string | 
**dbuser** | **str** | Dbuser | 
**host_patterns** | **List[str]** | Host Patterns | [optional] 

## Example

```python
from ha_sdk_python.models.hosting_db_user_create_request_content import HostingDbUserCreateRequestContent

# TODO update the JSON string below
json = "{}"
# create an instance of HostingDbUserCreateRequestContent from a JSON string
hosting_db_user_create_request_content_instance = HostingDbUserCreateRequestContent.from_json(json)
# print the JSON string representation of the object
print(HostingDbUserCreateRequestContent.to_json())

# convert the object into a dict
hosting_db_user_create_request_content_dict = hosting_db_user_create_request_content_instance.to_dict()
# create an instance of HostingDbUserCreateRequestContent from a dict
hosting_db_user_create_request_content_from_dict = HostingDbUserCreateRequestContent.from_dict(hosting_db_user_create_request_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


