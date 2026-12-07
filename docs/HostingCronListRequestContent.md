# HostingCronListRequestContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_id** | **str** | Service ID - must be sent as a string | 

## Example

```python
from ha_sdk_python.models.hosting_cron_list_request_content import HostingCronListRequestContent

# TODO update the JSON string below
json = "{}"
# create an instance of HostingCronListRequestContent from a JSON string
hosting_cron_list_request_content_instance = HostingCronListRequestContent.from_json(json)
# print the JSON string representation of the object
print(HostingCronListRequestContent.to_json())

# convert the object into a dict
hosting_cron_list_request_content_dict = hosting_cron_list_request_content_instance.to_dict()
# create an instance of HostingCronListRequestContent from a dict
hosting_cron_list_request_content_from_dict = HostingCronListRequestContent.from_dict(hosting_cron_list_request_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


