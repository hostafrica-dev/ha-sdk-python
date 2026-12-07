# DomainRedirectDnsStatus

DNS readiness flags for domain redirect setup

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**zone_missing** | **bool** | True when the domain has no DNS zone yet | [optional] 
**zone_exists** | **bool** | Passed through when upstream sends it. On get-redirect-details it is the complement of zone_missing. Omitted from add-redirect, which returns preflight fields only. | [optional] 
**has_a_record** | **bool** | True when the names this redirect serves already point at the redirector. A fixed URL checks @ and www. A bare-to-www redirect (apex_to_www) checks @ only. A www-to-bare redirect checks www only. | [optional] 
**override_required** | **bool** | True when conflicting @/www A records require override&#x3D;true on add-redirect | [optional] 
**uses_our_nameservers** | **bool** | Advisory: true when the domain is delegated to HostAfrica nameservers | [optional] 
**https_ready** | **bool** | True when authoritative DNS for the redirect names is ready for HTTPS. Omitted when no redirect is configured or upstream did not run preflight. | [optional] 
**preflight_code** | **str** | Preflight failure code when https_ready is false (e.g. dns_ns_unreachable). Omitted when ready or not applicable. | [optional] 
**preflight_name** | **str** | Hostname that failed preflight. Omitted when none failed. | [optional] 
**conflicting_records** | [**List[DomainRedirectConflictingRecord]**](DomainRedirectConflictingRecord.md) | Conflicting A records that would be replaced when override&#x3D;true. Omitted when there are none. | [optional] 

## Example

```python
from ha_sdk_python.models.domain_redirect_dns_status import DomainRedirectDnsStatus

# TODO update the JSON string below
json = "{}"
# create an instance of DomainRedirectDnsStatus from a JSON string
domain_redirect_dns_status_instance = DomainRedirectDnsStatus.from_json(json)
# print the JSON string representation of the object
print(DomainRedirectDnsStatus.to_json())

# convert the object into a dict
domain_redirect_dns_status_dict = domain_redirect_dns_status_instance.to_dict()
# create an instance of DomainRedirectDnsStatus from a dict
domain_redirect_dns_status_from_dict = DomainRedirectDnsStatus.from_dict(domain_redirect_dns_status_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


