# CreateHmailForwarderRequestContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_id** | **str** | Service ID - must be sent as a string | 
**address** | **str** | Forwarder source address | 
**forward_to** | **List[str]** | Destination address(es) to forward to | 

## Example

```python
from ha_sdk_python.models.create_hmail_forwarder_request_content import CreateHmailForwarderRequestContent

# TODO update the JSON string below
json = "{}"
# create an instance of CreateHmailForwarderRequestContent from a JSON string
create_hmail_forwarder_request_content_instance = CreateHmailForwarderRequestContent.from_json(json)
# print the JSON string representation of the object
print(CreateHmailForwarderRequestContent.to_json())

# convert the object into a dict
create_hmail_forwarder_request_content_dict = create_hmail_forwarder_request_content_instance.to_dict()
# create an instance of CreateHmailForwarderRequestContent from a dict
create_hmail_forwarder_request_content_from_dict = CreateHmailForwarderRequestContent.from_dict(create_hmail_forwarder_request_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


