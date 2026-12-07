# HMailAlias


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**user_id** | **str** | Mailbox login that owns the alias | [optional] 
**alias** | **str** | Alias email address | [optional] 
**primary_email** | **str** | Primary email of the mailbox | [optional] 

## Example

```python
from ha_sdk_python.models.h_mail_alias import HMailAlias

# TODO update the JSON string below
json = "{}"
# create an instance of HMailAlias from a JSON string
h_mail_alias_instance = HMailAlias.from_json(json)
# print the JSON string representation of the object
print(HMailAlias.to_json())

# convert the object into a dict
h_mail_alias_dict = h_mail_alias_instance.to_dict()
# create an instance of HMailAlias from a dict
h_mail_alias_from_dict = HMailAlias.from_dict(h_mail_alias_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


