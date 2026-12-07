# GetHmailServiceInfoData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **str** | Status message indicating the result | 
**service_id** | **str** | WHMCS service id | [optional] 
**domain** | **str** | Service mail domain | [optional] 
**context_name** | **str** | Open-Xchange context name | [optional] 
**hostname** | **str** | OX API hostname | [optional] 
**ssl_enabled** | **bool** | Whether the OX API uses HTTPS | [optional] 

## Example

```python
from ha_sdk_python.models.get_hmail_service_info_data import GetHmailServiceInfoData

# TODO update the JSON string below
json = "{}"
# create an instance of GetHmailServiceInfoData from a JSON string
get_hmail_service_info_data_instance = GetHmailServiceInfoData.from_json(json)
# print the JSON string representation of the object
print(GetHmailServiceInfoData.to_json())

# convert the object into a dict
get_hmail_service_info_data_dict = get_hmail_service_info_data_instance.to_dict()
# create an instance of GetHmailServiceInfoData from a dict
get_hmail_service_info_data_from_dict = GetHmailServiceInfoData.from_dict(get_hmail_service_info_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


