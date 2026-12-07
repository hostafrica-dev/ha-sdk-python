# HostingSessionUserConfigData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**username** | **str** |  | [optional] 
**name** | **str** |  | [optional] 
**user_type** | **str** |  | [optional] 
**domain** | **str** |  | [optional] 
**domains** | **List[str]** | List of strings | [optional] 
**date_created** | **str** |  | [optional] 
**suspended** | **bool** |  | [optional] 
**account** | **bool** |  | [optional] 
**aftp** | **bool** |  | [optional] 
**catch_all** | **bool** |  | [optional] 
**cgi** | **bool** |  | [optional] 
**clamav** | **bool** |  | [optional] 
**cron** | **bool** |  | [optional] 
**dns_control** | **bool** |  | [optional] 
**git** | **bool** |  | [optional] 
**login_keys** | **bool** |  | [optional] 
**nginx_unit** | **bool** |  | [optional] 
**php** | **bool** |  | [optional] 
**redis** | **bool** |  | [optional] 
**spam** | **bool** |  | [optional] 
**ssh** | **bool** |  | [optional] 
**ssl** | **bool** |  | [optional] 
**two_step_auth** | **bool** |  | [optional] 
**two_step_auth_report_failures** | **bool** |  | [optional] 
**wordpress** | **bool** |  | [optional] 
**autoresponders_lim** | **int** |  | [optional] 
**bandwidth_lim** | **int** |  | [optional] 
**domain_pointers_lim** | **int** |  | [optional] 
**domains_lim** | **int** |  | [optional] 
**email_accounts_lim** | **int** |  | [optional] 
**email_forwarders_lim** | **int** |  | [optional] 
**ftp_accounts_lim** | **int** |  | [optional] 
**inode_lim** | **int** |  | [optional] 
**mailing_lists_lim** | **int** |  | [optional] 
**my_sql_databases_lim** | **int** |  | [optional] 
**quota_lim** | **int** |  | [optional] 
**subdomains_lim** | **int** |  | [optional] 
**users_lim** | **int** |  | [optional] 
**users_manage_domains** | **int** |  | [optional] 

## Example

```python
from ha_sdk_python.models.hosting_session_user_config_data import HostingSessionUserConfigData

# TODO update the JSON string below
json = "{}"
# create an instance of HostingSessionUserConfigData from a JSON string
hosting_session_user_config_data_instance = HostingSessionUserConfigData.from_json(json)
# print the JSON string representation of the object
print(HostingSessionUserConfigData.to_json())

# convert the object into a dict
hosting_session_user_config_data_dict = hosting_session_user_config_data_instance.to_dict()
# create an instance of HostingSessionUserConfigData from a dict
hosting_session_user_config_data_from_dict = HostingSessionUserConfigData.from_dict(hosting_session_user_config_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


