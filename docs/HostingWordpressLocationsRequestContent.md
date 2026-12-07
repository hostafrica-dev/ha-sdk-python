# HostingWordpressLocationsRequestContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_id** | **str** | Service ID - must be sent as a string | 
**domain** | **str** | domain | 

## Example

```python
from ha_sdk_python.models.hosting_wordpress_locations_request_content import HostingWordpressLocationsRequestContent

# TODO update the JSON string below
json = "{}"
# create an instance of HostingWordpressLocationsRequestContent from a JSON string
hosting_wordpress_locations_request_content_instance = HostingWordpressLocationsRequestContent.from_json(json)
# print the JSON string representation of the object
print(HostingWordpressLocationsRequestContent.to_json())

# convert the object into a dict
hosting_wordpress_locations_request_content_dict = hosting_wordpress_locations_request_content_instance.to_dict()
# create an instance of HostingWordpressLocationsRequestContent from a dict
hosting_wordpress_locations_request_content_from_dict = HostingWordpressLocationsRequestContent.from_dict(hosting_wordpress_locations_request_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


