# ListHmailServicesResponseContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**OperationStatus**](OperationStatus.md) |  | 
**data** | [**ListHmailServicesData**](ListHmailServicesData.md) |  | 

## Example

```python
from ha_sdk_python.models.list_hmail_services_response_content import ListHmailServicesResponseContent

# TODO update the JSON string below
json = "{}"
# create an instance of ListHmailServicesResponseContent from a JSON string
list_hmail_services_response_content_instance = ListHmailServicesResponseContent.from_json(json)
# print the JSON string representation of the object
print(ListHmailServicesResponseContent.to_json())

# convert the object into a dict
list_hmail_services_response_content_dict = list_hmail_services_response_content_instance.to_dict()
# create an instance of ListHmailServicesResponseContent from a dict
list_hmail_services_response_content_from_dict = ListHmailServicesResponseContent.from_dict(list_hmail_services_response_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


