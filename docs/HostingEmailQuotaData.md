# HostingEmailQuotaData

Email quota breakdown (DirectAdmin returns many values as strings).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**imap** | **str** |  | [optional] 
**imap_bytes** | **str** |  | [optional] 
**inbox** | **str** |  | [optional] 
**inbox_bytes** | **str** |  | [optional] 
**quota** | **str** |  | [optional] 
**spam** | **str** |  | [optional] 
**spam_bytes** | **str** |  | [optional] 
**total** | **str** |  | [optional] 
**total_bytes** | **str** |  | [optional] 
**webmail** | **str** |  | [optional] 
**webmail_bytes** | **str** |  | [optional] 

## Example

```python
from ha_sdk_python.models.hosting_email_quota_data import HostingEmailQuotaData

# TODO update the JSON string below
json = "{}"
# create an instance of HostingEmailQuotaData from a JSON string
hosting_email_quota_data_instance = HostingEmailQuotaData.from_json(json)
# print the JSON string representation of the object
print(HostingEmailQuotaData.to_json())

# convert the object into a dict
hosting_email_quota_data_dict = hosting_email_quota_data_instance.to_dict()
# create an instance of HostingEmailQuotaData from a dict
hosting_email_quota_data_from_dict = HostingEmailQuotaData.from_dict(hosting_email_quota_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


