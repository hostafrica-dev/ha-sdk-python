# CreateHmailForwarderResponseContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**OperationStatus**](OperationStatus.md) |  | 
**data** | [**CreateHmailForwarderData**](CreateHmailForwarderData.md) |  | 

## Example

```python
from ha_sdk_python.models.create_hmail_forwarder_response_content import CreateHmailForwarderResponseContent

# TODO update the JSON string below
json = "{}"
# create an instance of CreateHmailForwarderResponseContent from a JSON string
create_hmail_forwarder_response_content_instance = CreateHmailForwarderResponseContent.from_json(json)
# print the JSON string representation of the object
print(CreateHmailForwarderResponseContent.to_json())

# convert the object into a dict
create_hmail_forwarder_response_content_dict = create_hmail_forwarder_response_content_instance.to_dict()
# create an instance of CreateHmailForwarderResponseContent from a dict
create_hmail_forwarder_response_content_from_dict = CreateHmailForwarderResponseContent.from_dict(create_hmail_forwarder_response_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


