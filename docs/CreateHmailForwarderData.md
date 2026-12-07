# CreateHmailForwarderData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **str** | Status message indicating the result | 
**address** | **str** | Forwarder source address | [optional] 
**forward_to** | **List[str]** | Destination addresses | [optional] 
**quota_remaining** | **int** | Remaining forwarder quota slots when reported | [optional] 

## Example

```python
from ha_sdk_python.models.create_hmail_forwarder_data import CreateHmailForwarderData

# TODO update the JSON string below
json = "{}"
# create an instance of CreateHmailForwarderData from a JSON string
create_hmail_forwarder_data_instance = CreateHmailForwarderData.from_json(json)
# print the JSON string representation of the object
print(CreateHmailForwarderData.to_json())

# convert the object into a dict
create_hmail_forwarder_data_dict = create_hmail_forwarder_data_instance.to_dict()
# create an instance of CreateHmailForwarderData from a dict
create_hmail_forwarder_data_from_dict = CreateHmailForwarderData.from_dict(create_hmail_forwarder_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


