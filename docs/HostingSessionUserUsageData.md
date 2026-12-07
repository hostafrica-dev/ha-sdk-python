# HostingSessionUserUsageData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**db_quota_bytes** | **int** |  | [optional] 
**email_deliveries** | **int** |  | [optional] 
**email_deliveries_incoming** | **int** |  | [optional] 
**email_deliveries_outgoing** | **int** |  | [optional] 
**email_quota_bytes** | **int** |  | [optional] 
**other_quota_bytes** | **int** |  | [optional] 
**quota_without_system_bytes** | **int** |  | [optional] 
**autoresponders** | [**HostingResourceUsage**](HostingResourceUsage.md) |  | [optional] 
**bandwidth_bytes** | [**HostingResourceUsage**](HostingResourceUsage.md) |  | [optional] 
**domain_pointers** | [**HostingResourceUsage**](HostingResourceUsage.md) |  | [optional] 
**domains** | [**HostingResourceUsage**](HostingResourceUsage.md) |  | [optional] 
**email_accounts** | [**HostingResourceUsage**](HostingResourceUsage.md) |  | [optional] 
**email_forwarders** | [**HostingResourceUsage**](HostingResourceUsage.md) |  | [optional] 
**ftp_accounts** | [**HostingResourceUsage**](HostingResourceUsage.md) |  | [optional] 
**inode** | [**HostingResourceUsage**](HostingResourceUsage.md) |  | [optional] 
**mailing_lists** | [**HostingResourceUsage**](HostingResourceUsage.md) |  | [optional] 
**my_sql_databases** | [**HostingResourceUsage**](HostingResourceUsage.md) |  | [optional] 
**quota_bytes** | [**HostingResourceUsage**](HostingResourceUsage.md) |  | [optional] 
**subdomains** | [**HostingResourceUsage**](HostingResourceUsage.md) |  | [optional] 

## Example

```python
from ha_sdk_python.models.hosting_session_user_usage_data import HostingSessionUserUsageData

# TODO update the JSON string below
json = "{}"
# create an instance of HostingSessionUserUsageData from a JSON string
hosting_session_user_usage_data_instance = HostingSessionUserUsageData.from_json(json)
# print the JSON string representation of the object
print(HostingSessionUserUsageData.to_json())

# convert the object into a dict
hosting_session_user_usage_data_dict = hosting_session_user_usage_data_instance.to_dict()
# create an instance of HostingSessionUserUsageData from a dict
hosting_session_user_usage_data_from_dict = HostingSessionUserUsageData.from_dict(hosting_session_user_usage_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


