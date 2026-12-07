# HostingDatabasesGetResponseContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**OperationStatus**](OperationStatus.md) |  | 
**data** | [**HostingDatabaseData**](HostingDatabaseData.md) |  | 

## Example

```python
from ha_sdk_python.models.hosting_databases_get_response_content import HostingDatabasesGetResponseContent

# TODO update the JSON string below
json = "{}"
# create an instance of HostingDatabasesGetResponseContent from a JSON string
hosting_databases_get_response_content_instance = HostingDatabasesGetResponseContent.from_json(json)
# print the JSON string representation of the object
print(HostingDatabasesGetResponseContent.to_json())

# convert the object into a dict
hosting_databases_get_response_content_dict = hosting_databases_get_response_content_instance.to_dict()
# create an instance of HostingDatabasesGetResponseContent from a dict
hosting_databases_get_response_content_from_dict = HostingDatabasesGetResponseContent.from_dict(hosting_databases_get_response_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


