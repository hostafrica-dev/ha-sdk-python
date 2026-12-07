# ListHmailForwardersData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **str** | Status message indicating the result | 
**forwarders** | [**List[HMailForwarder]**](HMailForwarder.md) | Forwarders on the service | 

## Example

```python
from ha_sdk_python.models.list_hmail_forwarders_data import ListHmailForwardersData

# TODO update the JSON string below
json = "{}"
# create an instance of ListHmailForwardersData from a JSON string
list_hmail_forwarders_data_instance = ListHmailForwardersData.from_json(json)
# print the JSON string representation of the object
print(ListHmailForwardersData.to_json())

# convert the object into a dict
list_hmail_forwarders_data_dict = list_hmail_forwarders_data_instance.to_dict()
# create an instance of ListHmailForwardersData from a dict
list_hmail_forwarders_data_from_dict = ListHmailForwardersData.from_dict(list_hmail_forwarders_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


