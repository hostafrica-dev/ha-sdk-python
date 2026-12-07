# HostingDatabasesCreateWithUserResponseContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**OperationStatus**](OperationStatus.md) |  | 
**data** | [**HostingToolResultData**](HostingToolResultData.md) |  | 

## Example

```python
from ha_sdk_python.models.hosting_databases_create_with_user_response_content import HostingDatabasesCreateWithUserResponseContent

# TODO update the JSON string below
json = "{}"
# create an instance of HostingDatabasesCreateWithUserResponseContent from a JSON string
hosting_databases_create_with_user_response_content_instance = HostingDatabasesCreateWithUserResponseContent.from_json(json)
# print the JSON string representation of the object
print(HostingDatabasesCreateWithUserResponseContent.to_json())

# convert the object into a dict
hosting_databases_create_with_user_response_content_dict = hosting_databases_create_with_user_response_content_instance.to_dict()
# create an instance of HostingDatabasesCreateWithUserResponseContent from a dict
hosting_databases_create_with_user_response_content_from_dict = HostingDatabasesCreateWithUserResponseContent.from_dict(hosting_databases_create_with_user_response_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


