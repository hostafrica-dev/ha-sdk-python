# HostingDatabasesListResponseContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**OperationStatus**](OperationStatus.md) |  | 
**data** | [**HostingDatabasesListData**](HostingDatabasesListData.md) |  | 

## Example

```python
from ha_sdk_python.models.hosting_databases_list_response_content import HostingDatabasesListResponseContent

# TODO update the JSON string below
json = "{}"
# create an instance of HostingDatabasesListResponseContent from a JSON string
hosting_databases_list_response_content_instance = HostingDatabasesListResponseContent.from_json(json)
# print the JSON string representation of the object
print(HostingDatabasesListResponseContent.to_json())

# convert the object into a dict
hosting_databases_list_response_content_dict = hosting_databases_list_response_content_instance.to_dict()
# create an instance of HostingDatabasesListResponseContent from a dict
hosting_databases_list_response_content_from_dict = HostingDatabasesListResponseContent.from_dict(hosting_databases_list_response_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


