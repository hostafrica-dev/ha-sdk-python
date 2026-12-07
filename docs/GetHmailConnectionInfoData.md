# GetHmailConnectionInfoData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **str** | Status message indicating the result | 
**webmail_url** | **str** | Webmail URL | [optional] 
**imap** | [**HMailMailServerEndpoint**](HMailMailServerEndpoint.md) |  | [optional] 
**pop3** | [**HMailMailServerEndpoint**](HMailMailServerEndpoint.md) |  | [optional] 
**smtp** | [**HMailMailServerEndpoint**](HMailMailServerEndpoint.md) |  | [optional] 
**smtp_alt** | [**HMailMailServerEndpoint**](HMailMailServerEndpoint.md) |  | [optional] 
**username_hint** | **str** | Username hint: use the full email address | [optional] 
**service_id** | **str** | Optional service id when the caller scoped the request | [optional] 

## Example

```python
from ha_sdk_python.models.get_hmail_connection_info_data import GetHmailConnectionInfoData

# TODO update the JSON string below
json = "{}"
# create an instance of GetHmailConnectionInfoData from a JSON string
get_hmail_connection_info_data_instance = GetHmailConnectionInfoData.from_json(json)
# print the JSON string representation of the object
print(GetHmailConnectionInfoData.to_json())

# convert the object into a dict
get_hmail_connection_info_data_dict = get_hmail_connection_info_data_instance.to_dict()
# create an instance of GetHmailConnectionInfoData from a dict
get_hmail_connection_info_data_from_dict = GetHmailConnectionInfoData.from_dict(get_hmail_connection_info_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


