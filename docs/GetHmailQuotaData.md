# GetHmailQuotaData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **str** | Status message indicating the result | 
**email_accounts** | [**HMailQuotaBucket**](HMailQuotaBucket.md) |  | [optional] 
**email_aliases** | [**HMailQuotaBucket**](HMailQuotaBucket.md) |  | [optional] 
**email_forwarders** | [**HMailQuotaBucket**](HMailQuotaBucket.md) |  | [optional] 

## Example

```python
from ha_sdk_python.models.get_hmail_quota_data import GetHmailQuotaData

# TODO update the JSON string below
json = "{}"
# create an instance of GetHmailQuotaData from a JSON string
get_hmail_quota_data_instance = GetHmailQuotaData.from_json(json)
# print the JSON string representation of the object
print(GetHmailQuotaData.to_json())

# convert the object into a dict
get_hmail_quota_data_dict = get_hmail_quota_data_instance.to_dict()
# create an instance of GetHmailQuotaData from a dict
get_hmail_quota_data_from_dict = GetHmailQuotaData.from_dict(get_hmail_quota_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


