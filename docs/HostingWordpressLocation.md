# HostingWordpressLocation


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**host** | **str** |  | [optional] 
**file_path** | **str** |  | [optional] 
**web_path** | **str** |  | [optional] 

## Example

```python
from ha_sdk_python.models.hosting_wordpress_location import HostingWordpressLocation

# TODO update the JSON string below
json = "{}"
# create an instance of HostingWordpressLocation from a JSON string
hosting_wordpress_location_instance = HostingWordpressLocation.from_json(json)
# print the JSON string representation of the object
print(HostingWordpressLocation.to_json())

# convert the object into a dict
hosting_wordpress_location_dict = hosting_wordpress_location_instance.to_dict()
# create an instance of HostingWordpressLocation from a dict
hosting_wordpress_location_from_dict = HostingWordpressLocation.from_dict(hosting_wordpress_location_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


