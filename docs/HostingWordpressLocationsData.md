# HostingWordpressLocationsData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**locations** | [**List[HostingWordpressLocation]**](HostingWordpressLocation.md) |  | 

## Example

```python
from ha_sdk_python.models.hosting_wordpress_locations_data import HostingWordpressLocationsData

# TODO update the JSON string below
json = "{}"
# create an instance of HostingWordpressLocationsData from a JSON string
hosting_wordpress_locations_data_instance = HostingWordpressLocationsData.from_json(json)
# print the JSON string representation of the object
print(HostingWordpressLocationsData.to_json())

# convert the object into a dict
hosting_wordpress_locations_data_dict = hosting_wordpress_locations_data_instance.to_dict()
# create an instance of HostingWordpressLocationsData from a dict
hosting_wordpress_locations_data_from_dict = HostingWordpressLocationsData.from_dict(hosting_wordpress_locations_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


