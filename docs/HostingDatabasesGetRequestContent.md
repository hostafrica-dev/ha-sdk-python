# HostingDatabasesGetRequestContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_id** | **str** | Service ID - must be sent as a string | 
**database** | **str** | Database | 

## Example

```python
from ha_sdk_python.models.hosting_databases_get_request_content import HostingDatabasesGetRequestContent

# TODO update the JSON string below
json = "{}"
# create an instance of HostingDatabasesGetRequestContent from a JSON string
hosting_databases_get_request_content_instance = HostingDatabasesGetRequestContent.from_json(json)
# print the JSON string representation of the object
print(HostingDatabasesGetRequestContent.to_json())

# convert the object into a dict
hosting_databases_get_request_content_dict = hosting_databases_get_request_content_instance.to_dict()
# create an instance of HostingDatabasesGetRequestContent from a dict
hosting_databases_get_request_content_from_dict = HostingDatabasesGetRequestContent.from_dict(hosting_databases_get_request_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


