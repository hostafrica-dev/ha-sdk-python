# HostingDatabasesListRequestContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_id** | **str** | Service ID - must be sent as a string | 
**no_size** | **bool** | No Size | [optional] 

## Example

```python
from ha_sdk_python.models.hosting_databases_list_request_content import HostingDatabasesListRequestContent

# TODO update the JSON string below
json = "{}"
# create an instance of HostingDatabasesListRequestContent from a JSON string
hosting_databases_list_request_content_instance = HostingDatabasesListRequestContent.from_json(json)
# print the JSON string representation of the object
print(HostingDatabasesListRequestContent.to_json())

# convert the object into a dict
hosting_databases_list_request_content_dict = hosting_databases_list_request_content_instance.to_dict()
# create an instance of HostingDatabasesListRequestContent from a dict
hosting_databases_list_request_content_from_dict = HostingDatabasesListRequestContent.from_dict(hosting_databases_list_request_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


