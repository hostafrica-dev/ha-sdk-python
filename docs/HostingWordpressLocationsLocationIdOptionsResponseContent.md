# HostingWordpressLocationsLocationIdOptionsResponseContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**OperationStatus**](OperationStatus.md) |  | 
**data** | [**HostingToolResultData**](HostingToolResultData.md) |  | 

## Example

```python
from ha_sdk_python.models.hosting_wordpress_locations_location_id_options_response_content import HostingWordpressLocationsLocationIdOptionsResponseContent

# TODO update the JSON string below
json = "{}"
# create an instance of HostingWordpressLocationsLocationIdOptionsResponseContent from a JSON string
hosting_wordpress_locations_location_id_options_response_content_instance = HostingWordpressLocationsLocationIdOptionsResponseContent.from_json(json)
# print the JSON string representation of the object
print(HostingWordpressLocationsLocationIdOptionsResponseContent.to_json())

# convert the object into a dict
hosting_wordpress_locations_location_id_options_response_content_dict = hosting_wordpress_locations_location_id_options_response_content_instance.to_dict()
# create an instance of HostingWordpressLocationsLocationIdOptionsResponseContent from a dict
hosting_wordpress_locations_location_id_options_response_content_from_dict = HostingWordpressLocationsLocationIdOptionsResponseContent.from_dict(hosting_wordpress_locations_location_id_options_response_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


