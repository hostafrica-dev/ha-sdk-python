# HostingPopQuotaResponseContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**OperationStatus**](OperationStatus.md) |  | 
**data** | [**HostingEmailQuotaData**](HostingEmailQuotaData.md) |  | 

## Example

```python
from ha_sdk_python.models.hosting_pop_quota_response_content import HostingPopQuotaResponseContent

# TODO update the JSON string below
json = "{}"
# create an instance of HostingPopQuotaResponseContent from a JSON string
hosting_pop_quota_response_content_instance = HostingPopQuotaResponseContent.from_json(json)
# print the JSON string representation of the object
print(HostingPopQuotaResponseContent.to_json())

# convert the object into a dict
hosting_pop_quota_response_content_dict = hosting_pop_quota_response_content_instance.to_dict()
# create an instance of HostingPopQuotaResponseContent from a dict
hosting_pop_quota_response_content_from_dict = HostingPopQuotaResponseContent.from_dict(hosting_pop_quota_response_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


