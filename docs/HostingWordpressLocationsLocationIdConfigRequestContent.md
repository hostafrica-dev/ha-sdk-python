# HostingWordpressLocationsLocationIdConfigRequestContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_id** | **str** | Service ID - must be sent as a string | 
**location_id** | **str** | location_id | 

## Example

```python
from ha_sdk_python.models.hosting_wordpress_locations_location_id_config_request_content import HostingWordpressLocationsLocationIdConfigRequestContent

# TODO update the JSON string below
json = "{}"
# create an instance of HostingWordpressLocationsLocationIdConfigRequestContent from a JSON string
hosting_wordpress_locations_location_id_config_request_content_instance = HostingWordpressLocationsLocationIdConfigRequestContent.from_json(json)
# print the JSON string representation of the object
print(HostingWordpressLocationsLocationIdConfigRequestContent.to_json())

# convert the object into a dict
hosting_wordpress_locations_location_id_config_request_content_dict = hosting_wordpress_locations_location_id_config_request_content_instance.to_dict()
# create an instance of HostingWordpressLocationsLocationIdConfigRequestContent from a dict
hosting_wordpress_locations_location_id_config_request_content_from_dict = HostingWordpressLocationsLocationIdConfigRequestContent.from_dict(hosting_wordpress_locations_location_id_config_request_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


