# ListHmailServicesData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **str** | Status message indicating the result | 
**services** | [**List[HMailServiceInfo]**](HMailServiceInfo.md) | HMailPlus services owned by the client | 
**total_count** | **int** | Count of services returned | [optional] 

## Example

```python
from ha_sdk_python.models.list_hmail_services_data import ListHmailServicesData

# TODO update the JSON string below
json = "{}"
# create an instance of ListHmailServicesData from a JSON string
list_hmail_services_data_instance = ListHmailServicesData.from_json(json)
# print the JSON string representation of the object
print(ListHmailServicesData.to_json())

# convert the object into a dict
list_hmail_services_data_dict = list_hmail_services_data_instance.to_dict()
# create an instance of ListHmailServicesData from a dict
list_hmail_services_data_from_dict = ListHmailServicesData.from_dict(list_hmail_services_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


