# HostingDatabasesCreateResponseContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**OperationStatus**](OperationStatus.md) |  | 
**data** | [**HostingToolResultData**](HostingToolResultData.md) |  | 

## Example

```python
from ha_sdk_python.models.hosting_databases_create_response_content import HostingDatabasesCreateResponseContent

# TODO update the JSON string below
json = "{}"
# create an instance of HostingDatabasesCreateResponseContent from a JSON string
hosting_databases_create_response_content_instance = HostingDatabasesCreateResponseContent.from_json(json)
# print the JSON string representation of the object
print(HostingDatabasesCreateResponseContent.to_json())

# convert the object into a dict
hosting_databases_create_response_content_dict = hosting_databases_create_response_content_instance.to_dict()
# create an instance of HostingDatabasesCreateResponseContent from a dict
hosting_databases_create_response_content_from_dict = HostingDatabasesCreateResponseContent.from_dict(hosting_databases_create_response_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


