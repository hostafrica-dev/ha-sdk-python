# HMailQuotaBucket


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**current** | **int** | Current usage count | [optional] 
**limit** | **int** | Configured limit (0 may mean unlimited depending on unlimited) | [optional] 
**remaining** | **int** | Remaining slots | [optional] 
**unlimited** | **bool** | True when the limit is treated as unlimited | [optional] 

## Example

```python
from ha_sdk_python.models.h_mail_quota_bucket import HMailQuotaBucket

# TODO update the JSON string below
json = "{}"
# create an instance of HMailQuotaBucket from a JSON string
h_mail_quota_bucket_instance = HMailQuotaBucket.from_json(json)
# print the JSON string representation of the object
print(HMailQuotaBucket.to_json())

# convert the object into a dict
h_mail_quota_bucket_dict = h_mail_quota_bucket_instance.to_dict()
# create an instance of HMailQuotaBucket from a dict
h_mail_quota_bucket_from_dict = HMailQuotaBucket.from_dict(h_mail_quota_bucket_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


