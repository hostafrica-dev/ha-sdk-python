# HMailServiceInfo

HMailPlus / openxchange service row from filtered GET /api/v1/services

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_id** | **str** | WHMCS hosting service id | 
**domain** | **str** | Service domain (mail domain) | [optional] 
**status** | **str** | Service status (e.g. Active, Suspended) | [optional] 
**product** | **str** | Product display name | [optional] 
**product_group** | **str** | Product group name | [optional] 
**product_module** | **str** | WHMCS server module (openxchange for HMailPlus) | [optional] 
**billing_cycle** | **str** | Billing cycle | [optional] 
**next_due_date** | **str** | Next due date | [optional] 
**registration_date** | **str** | Registration / create date | [optional] 

## Example

```python
from ha_sdk_python.models.h_mail_service_info import HMailServiceInfo

# TODO update the JSON string below
json = "{}"
# create an instance of HMailServiceInfo from a JSON string
h_mail_service_info_instance = HMailServiceInfo.from_json(json)
# print the JSON string representation of the object
print(HMailServiceInfo.to_json())

# convert the object into a dict
h_mail_service_info_dict = h_mail_service_info_instance.to_dict()
# create an instance of HMailServiceInfo from a dict
h_mail_service_info_from_dict = HMailServiceInfo.from_dict(h_mail_service_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


