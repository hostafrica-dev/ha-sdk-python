# HostingDatabasesCreateWithUserRequestContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_id** | **str** | Service ID - must be sent as a string | 
**database** | **str** | Database | 
**dbuser** | **str** | Dbuser | [optional] 
**charset** | **str** | Charset | [optional] 
**collation** | **str** | Collation | [optional] 
**host_patterns** | **List[str]** | Host Patterns | [optional] 
**privileges** | **Dict[str, bool]** | MySQL privilege flags for create-database-with-user. Keys are privilege names; values enable or disable them. | [optional] 

## Example

```python
from ha_sdk_python.models.hosting_databases_create_with_user_request_content import HostingDatabasesCreateWithUserRequestContent

# TODO update the JSON string below
json = "{}"
# create an instance of HostingDatabasesCreateWithUserRequestContent from a JSON string
hosting_databases_create_with_user_request_content_instance = HostingDatabasesCreateWithUserRequestContent.from_json(json)
# print the JSON string representation of the object
print(HostingDatabasesCreateWithUserRequestContent.to_json())

# convert the object into a dict
hosting_databases_create_with_user_request_content_dict = hosting_databases_create_with_user_request_content_instance.to_dict()
# create an instance of HostingDatabasesCreateWithUserRequestContent from a dict
hosting_databases_create_with_user_request_content_from_dict = HostingDatabasesCreateWithUserRequestContent.from_dict(hosting_databases_create_with_user_request_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


