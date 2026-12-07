# HostingEmailAccount


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**user** | **str** |  | 
**limit** | **int** |  | [optional] 
**quota** | **int** |  | [optional] 
**sent** | **int** |  | [optional] 
**usage** | **float** |  | [optional] 
**usage_bytes** | **float** |  | [optional] 

## Example

```python
from ha_sdk_python.models.hosting_email_account import HostingEmailAccount

# TODO update the JSON string below
json = "{}"
# create an instance of HostingEmailAccount from a JSON string
hosting_email_account_instance = HostingEmailAccount.from_json(json)
# print the JSON string representation of the object
print(HostingEmailAccount.to_json())

# convert the object into a dict
hosting_email_account_dict = hosting_email_account_instance.to_dict()
# create an instance of HostingEmailAccount from a dict
hosting_email_account_from_dict = HostingEmailAccount.from_dict(hosting_email_account_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


