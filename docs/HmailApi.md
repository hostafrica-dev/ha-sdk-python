# ha_sdk_python.HmailApi

All URIs are relative to *https://api.hostafrica.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_hmail_account**](HmailApi.md#create_hmail_account) | **POST** /hmail/create-hmail-account | 
[**create_hmail_alias**](HmailApi.md#create_hmail_alias) | **POST** /hmail/create-hmail-alias | 
[**create_hmail_forwarder**](HmailApi.md#create_hmail_forwarder) | **POST** /hmail/create-hmail-forwarder | 
[**delete_hmail_alias**](HmailApi.md#delete_hmail_alias) | **POST** /hmail/delete-hmail-alias | 
[**delete_hmail_forwarder**](HmailApi.md#delete_hmail_forwarder) | **POST** /hmail/delete-hmail-forwarder | 
[**get_hmail_connection_info**](HmailApi.md#get_hmail_connection_info) | **POST** /hmail/get-hmail-connection-info | 
[**get_hmail_quota**](HmailApi.md#get_hmail_quota) | **POST** /hmail/get-hmail-quota | 
[**get_hmail_service_info**](HmailApi.md#get_hmail_service_info) | **POST** /hmail/get-hmail-service-info | 
[**list_hmail_accounts**](HmailApi.md#list_hmail_accounts) | **POST** /hmail/list-hmail-accounts | 
[**list_hmail_aliases**](HmailApi.md#list_hmail_aliases) | **POST** /hmail/list-hmail-aliases | 
[**list_hmail_forwarders**](HmailApi.md#list_hmail_forwarders) | **POST** /hmail/list-hmail-forwarders | 
[**list_hmail_services**](HmailApi.md#list_hmail_services) | **POST** /hmail/list-hmail-services | 
[**update_hmail_account**](HmailApi.md#update_hmail_account) | **POST** /hmail/update-hmail-account | 


# **create_hmail_account**
> CreateHmailAccountResponseContent create_hmail_account(create_hmail_account_request_content)

Creates a mailbox on an HMailPlus service. Upstream manage action: create_email_account. Pass local part or full address in mail; password is never logged. first_name and last_name are required: the mailbox provider rejects creation when either is missing.

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.create_hmail_account_request_content import CreateHmailAccountRequestContent
from ha_sdk_python.models.create_hmail_account_response_content import CreateHmailAccountResponseContent
from ha_sdk_python.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.hostafrica.com
# See configuration.py for a list of all supported configuration parameters.
configuration = ha_sdk_python.Configuration(
    host = "https://api.hostafrica.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: BearerAuth
configuration = ha_sdk_python.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ha_sdk_python.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ha_sdk_python.HmailApi(api_client)
    create_hmail_account_request_content = ha_sdk_python.CreateHmailAccountRequestContent() # CreateHmailAccountRequestContent | 

    try:
        api_response = api_instance.create_hmail_account(create_hmail_account_request_content)
        print("The response of HmailApi->create_hmail_account:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HmailApi->create_hmail_account: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_hmail_account_request_content** | [**CreateHmailAccountRequestContent**](CreateHmailAccountRequestContent.md)|  | 

### Return type

[**CreateHmailAccountResponseContent**](CreateHmailAccountResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | CreateHmailAccount 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**404** | ResourceNotFoundError 404 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_hmail_alias**
> CreateHmailAliasResponseContent create_hmail_alias(create_hmail_alias_request_content)

Creates an alias for a mailbox. Upstream manage action: create_email_alias.

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.create_hmail_alias_request_content import CreateHmailAliasRequestContent
from ha_sdk_python.models.create_hmail_alias_response_content import CreateHmailAliasResponseContent
from ha_sdk_python.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.hostafrica.com
# See configuration.py for a list of all supported configuration parameters.
configuration = ha_sdk_python.Configuration(
    host = "https://api.hostafrica.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: BearerAuth
configuration = ha_sdk_python.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ha_sdk_python.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ha_sdk_python.HmailApi(api_client)
    create_hmail_alias_request_content = ha_sdk_python.CreateHmailAliasRequestContent() # CreateHmailAliasRequestContent | 

    try:
        api_response = api_instance.create_hmail_alias(create_hmail_alias_request_content)
        print("The response of HmailApi->create_hmail_alias:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HmailApi->create_hmail_alias: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_hmail_alias_request_content** | [**CreateHmailAliasRequestContent**](CreateHmailAliasRequestContent.md)|  | 

### Return type

[**CreateHmailAliasResponseContent**](CreateHmailAliasResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | CreateHmailAlias 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**404** | ResourceNotFoundError 404 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_hmail_forwarder**
> CreateHmailForwarderResponseContent create_hmail_forwarder(create_hmail_forwarder_request_content)

Creates an email forwarder. Upstream manage action: create_email_forwarder.

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.create_hmail_forwarder_request_content import CreateHmailForwarderRequestContent
from ha_sdk_python.models.create_hmail_forwarder_response_content import CreateHmailForwarderResponseContent
from ha_sdk_python.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.hostafrica.com
# See configuration.py for a list of all supported configuration parameters.
configuration = ha_sdk_python.Configuration(
    host = "https://api.hostafrica.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: BearerAuth
configuration = ha_sdk_python.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ha_sdk_python.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ha_sdk_python.HmailApi(api_client)
    create_hmail_forwarder_request_content = ha_sdk_python.CreateHmailForwarderRequestContent() # CreateHmailForwarderRequestContent | 

    try:
        api_response = api_instance.create_hmail_forwarder(create_hmail_forwarder_request_content)
        print("The response of HmailApi->create_hmail_forwarder:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HmailApi->create_hmail_forwarder: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_hmail_forwarder_request_content** | [**CreateHmailForwarderRequestContent**](CreateHmailForwarderRequestContent.md)|  | 

### Return type

[**CreateHmailForwarderResponseContent**](CreateHmailForwarderResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | CreateHmailForwarder 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**404** | ResourceNotFoundError 404 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_hmail_alias**
> DeleteHmailAliasResponseContent delete_hmail_alias(delete_hmail_alias_request_content)

Deletes an alias from a mailbox. Upstream manage action: delete_email_alias.

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.delete_hmail_alias_request_content import DeleteHmailAliasRequestContent
from ha_sdk_python.models.delete_hmail_alias_response_content import DeleteHmailAliasResponseContent
from ha_sdk_python.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.hostafrica.com
# See configuration.py for a list of all supported configuration parameters.
configuration = ha_sdk_python.Configuration(
    host = "https://api.hostafrica.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: BearerAuth
configuration = ha_sdk_python.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ha_sdk_python.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ha_sdk_python.HmailApi(api_client)
    delete_hmail_alias_request_content = ha_sdk_python.DeleteHmailAliasRequestContent() # DeleteHmailAliasRequestContent | 

    try:
        api_response = api_instance.delete_hmail_alias(delete_hmail_alias_request_content)
        print("The response of HmailApi->delete_hmail_alias:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HmailApi->delete_hmail_alias: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **delete_hmail_alias_request_content** | [**DeleteHmailAliasRequestContent**](DeleteHmailAliasRequestContent.md)|  | 

### Return type

[**DeleteHmailAliasResponseContent**](DeleteHmailAliasResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | DeleteHmailAlias 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**404** | ResourceNotFoundError 404 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_hmail_forwarder**
> DeleteHmailForwarderResponseContent delete_hmail_forwarder(delete_hmail_forwarder_request_content)

Deletes an email forwarder by source address. Upstream manage action: delete_email_forwarder.

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.delete_hmail_forwarder_request_content import DeleteHmailForwarderRequestContent
from ha_sdk_python.models.delete_hmail_forwarder_response_content import DeleteHmailForwarderResponseContent
from ha_sdk_python.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.hostafrica.com
# See configuration.py for a list of all supported configuration parameters.
configuration = ha_sdk_python.Configuration(
    host = "https://api.hostafrica.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: BearerAuth
configuration = ha_sdk_python.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ha_sdk_python.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ha_sdk_python.HmailApi(api_client)
    delete_hmail_forwarder_request_content = ha_sdk_python.DeleteHmailForwarderRequestContent() # DeleteHmailForwarderRequestContent | 

    try:
        api_response = api_instance.delete_hmail_forwarder(delete_hmail_forwarder_request_content)
        print("The response of HmailApi->delete_hmail_forwarder:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HmailApi->delete_hmail_forwarder: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **delete_hmail_forwarder_request_content** | [**DeleteHmailForwarderRequestContent**](DeleteHmailForwarderRequestContent.md)|  | 

### Return type

[**DeleteHmailForwarderResponseContent**](DeleteHmailForwarderResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | DeleteHmailForwarder 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**404** | ResourceNotFoundError 404 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_hmail_connection_info**
> GetHmailConnectionInfoResponseContent get_hmail_connection_info(get_hmail_connection_info_request_content=get_hmail_connection_info_request_content)

Returns HMailPlus IMAP/POP3/SMTP and webmail connection settings (static HostAfrica HMailPlus hosts). Optionally scopes to a service_id for agents that already resolved the service.

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.get_hmail_connection_info_request_content import GetHmailConnectionInfoRequestContent
from ha_sdk_python.models.get_hmail_connection_info_response_content import GetHmailConnectionInfoResponseContent
from ha_sdk_python.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.hostafrica.com
# See configuration.py for a list of all supported configuration parameters.
configuration = ha_sdk_python.Configuration(
    host = "https://api.hostafrica.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: BearerAuth
configuration = ha_sdk_python.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ha_sdk_python.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ha_sdk_python.HmailApi(api_client)
    get_hmail_connection_info_request_content = ha_sdk_python.GetHmailConnectionInfoRequestContent() # GetHmailConnectionInfoRequestContent |  (optional)

    try:
        api_response = api_instance.get_hmail_connection_info(get_hmail_connection_info_request_content=get_hmail_connection_info_request_content)
        print("The response of HmailApi->get_hmail_connection_info:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HmailApi->get_hmail_connection_info: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **get_hmail_connection_info_request_content** | [**GetHmailConnectionInfoRequestContent**](GetHmailConnectionInfoRequestContent.md)|  | [optional] 

### Return type

[**GetHmailConnectionInfoResponseContent**](GetHmailConnectionInfoResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | GetHmailConnectionInfo 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_hmail_quota**
> GetHmailQuotaResponseContent get_hmail_quota(get_hmail_quota_request_content)

Returns mailbox, alias, and forwarder quota usage for an HMailPlus service. Upstream manage action: get_quota_info.

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.get_hmail_quota_request_content import GetHmailQuotaRequestContent
from ha_sdk_python.models.get_hmail_quota_response_content import GetHmailQuotaResponseContent
from ha_sdk_python.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.hostafrica.com
# See configuration.py for a list of all supported configuration parameters.
configuration = ha_sdk_python.Configuration(
    host = "https://api.hostafrica.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: BearerAuth
configuration = ha_sdk_python.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ha_sdk_python.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ha_sdk_python.HmailApi(api_client)
    get_hmail_quota_request_content = ha_sdk_python.GetHmailQuotaRequestContent() # GetHmailQuotaRequestContent | 

    try:
        api_response = api_instance.get_hmail_quota(get_hmail_quota_request_content)
        print("The response of HmailApi->get_hmail_quota:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HmailApi->get_hmail_quota: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **get_hmail_quota_request_content** | [**GetHmailQuotaRequestContent**](GetHmailQuotaRequestContent.md)|  | 

### Return type

[**GetHmailQuotaResponseContent**](GetHmailQuotaResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | GetHmailQuota 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**404** | ResourceNotFoundError 404 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_hmail_service_info**
> GetHmailServiceInfoResponseContent get_hmail_service_info(get_hmail_service_info_request_content)

Returns basic HMailPlus service info (domain, context, hostname). Upstream manage action: get_service_info.

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.get_hmail_service_info_request_content import GetHmailServiceInfoRequestContent
from ha_sdk_python.models.get_hmail_service_info_response_content import GetHmailServiceInfoResponseContent
from ha_sdk_python.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.hostafrica.com
# See configuration.py for a list of all supported configuration parameters.
configuration = ha_sdk_python.Configuration(
    host = "https://api.hostafrica.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: BearerAuth
configuration = ha_sdk_python.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ha_sdk_python.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ha_sdk_python.HmailApi(api_client)
    get_hmail_service_info_request_content = ha_sdk_python.GetHmailServiceInfoRequestContent() # GetHmailServiceInfoRequestContent | 

    try:
        api_response = api_instance.get_hmail_service_info(get_hmail_service_info_request_content)
        print("The response of HmailApi->get_hmail_service_info:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HmailApi->get_hmail_service_info: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **get_hmail_service_info_request_content** | [**GetHmailServiceInfoRequestContent**](GetHmailServiceInfoRequestContent.md)|  | 

### Return type

[**GetHmailServiceInfoResponseContent**](GetHmailServiceInfoResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | GetHmailServiceInfo 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**404** | ResourceNotFoundError 404 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_hmail_accounts**
> ListHmailAccountsResponseContent list_hmail_accounts(list_hmail_accounts_request_content)

Lists mailboxes on an HMailPlus service. Upstream manage action: get_email_accounts.

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.list_hmail_accounts_request_content import ListHmailAccountsRequestContent
from ha_sdk_python.models.list_hmail_accounts_response_content import ListHmailAccountsResponseContent
from ha_sdk_python.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.hostafrica.com
# See configuration.py for a list of all supported configuration parameters.
configuration = ha_sdk_python.Configuration(
    host = "https://api.hostafrica.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: BearerAuth
configuration = ha_sdk_python.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ha_sdk_python.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ha_sdk_python.HmailApi(api_client)
    list_hmail_accounts_request_content = ha_sdk_python.ListHmailAccountsRequestContent() # ListHmailAccountsRequestContent | 

    try:
        api_response = api_instance.list_hmail_accounts(list_hmail_accounts_request_content)
        print("The response of HmailApi->list_hmail_accounts:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HmailApi->list_hmail_accounts: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **list_hmail_accounts_request_content** | [**ListHmailAccountsRequestContent**](ListHmailAccountsRequestContent.md)|  | 

### Return type

[**ListHmailAccountsResponseContent**](ListHmailAccountsResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | ListHmailAccounts 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**404** | ResourceNotFoundError 404 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_hmail_aliases**
> ListHmailAliasesResponseContent list_hmail_aliases(list_hmail_aliases_request_content)

Lists email aliases on an HMailPlus service. Upstream manage action: get_email_aliases.

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.list_hmail_aliases_request_content import ListHmailAliasesRequestContent
from ha_sdk_python.models.list_hmail_aliases_response_content import ListHmailAliasesResponseContent
from ha_sdk_python.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.hostafrica.com
# See configuration.py for a list of all supported configuration parameters.
configuration = ha_sdk_python.Configuration(
    host = "https://api.hostafrica.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: BearerAuth
configuration = ha_sdk_python.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ha_sdk_python.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ha_sdk_python.HmailApi(api_client)
    list_hmail_aliases_request_content = ha_sdk_python.ListHmailAliasesRequestContent() # ListHmailAliasesRequestContent | 

    try:
        api_response = api_instance.list_hmail_aliases(list_hmail_aliases_request_content)
        print("The response of HmailApi->list_hmail_aliases:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HmailApi->list_hmail_aliases: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **list_hmail_aliases_request_content** | [**ListHmailAliasesRequestContent**](ListHmailAliasesRequestContent.md)|  | 

### Return type

[**ListHmailAliasesResponseContent**](ListHmailAliasesResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | ListHmailAliases 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**404** | ResourceNotFoundError 404 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_hmail_forwarders**
> ListHmailForwardersResponseContent list_hmail_forwarders(list_hmail_forwarders_request_content)

Lists email forwarders on an HMailPlus service. Upstream manage action: get_email_forwarders.

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.list_hmail_forwarders_request_content import ListHmailForwardersRequestContent
from ha_sdk_python.models.list_hmail_forwarders_response_content import ListHmailForwardersResponseContent
from ha_sdk_python.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.hostafrica.com
# See configuration.py for a list of all supported configuration parameters.
configuration = ha_sdk_python.Configuration(
    host = "https://api.hostafrica.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: BearerAuth
configuration = ha_sdk_python.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ha_sdk_python.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ha_sdk_python.HmailApi(api_client)
    list_hmail_forwarders_request_content = ha_sdk_python.ListHmailForwardersRequestContent() # ListHmailForwardersRequestContent | 

    try:
        api_response = api_instance.list_hmail_forwarders(list_hmail_forwarders_request_content)
        print("The response of HmailApi->list_hmail_forwarders:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HmailApi->list_hmail_forwarders: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **list_hmail_forwarders_request_content** | [**ListHmailForwardersRequestContent**](ListHmailForwardersRequestContent.md)|  | 

### Return type

[**ListHmailForwardersResponseContent**](ListHmailForwardersResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | ListHmailForwarders 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**404** | ResourceNotFoundError 404 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_hmail_services**
> ListHmailServicesResponseContent list_hmail_services()

Lists HMailPlus (Open-Xchange) email services for the authenticated client. Filters upstream GET /api/v1/services to product_module=openxchange.

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.list_hmail_services_response_content import ListHmailServicesResponseContent
from ha_sdk_python.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.hostafrica.com
# See configuration.py for a list of all supported configuration parameters.
configuration = ha_sdk_python.Configuration(
    host = "https://api.hostafrica.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: BearerAuth
configuration = ha_sdk_python.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ha_sdk_python.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ha_sdk_python.HmailApi(api_client)

    try:
        api_response = api_instance.list_hmail_services()
        print("The response of HmailApi->list_hmail_services:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HmailApi->list_hmail_services: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**ListHmailServicesResponseContent**](ListHmailServicesResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | ListHmailServices 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_hmail_account**
> UpdateHmailAccountResponseContent update_hmail_account(update_hmail_account_request_content)

Updates a mailbox on an HMailPlus service (name fields, display name, optional password). Upstream manage action: update_email_account.

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.update_hmail_account_request_content import UpdateHmailAccountRequestContent
from ha_sdk_python.models.update_hmail_account_response_content import UpdateHmailAccountResponseContent
from ha_sdk_python.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.hostafrica.com
# See configuration.py for a list of all supported configuration parameters.
configuration = ha_sdk_python.Configuration(
    host = "https://api.hostafrica.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: BearerAuth
configuration = ha_sdk_python.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ha_sdk_python.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ha_sdk_python.HmailApi(api_client)
    update_hmail_account_request_content = ha_sdk_python.UpdateHmailAccountRequestContent() # UpdateHmailAccountRequestContent | 

    try:
        api_response = api_instance.update_hmail_account(update_hmail_account_request_content)
        print("The response of HmailApi->update_hmail_account:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HmailApi->update_hmail_account: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **update_hmail_account_request_content** | [**UpdateHmailAccountRequestContent**](UpdateHmailAccountRequestContent.md)|  | 

### Return type

[**UpdateHmailAccountResponseContent**](UpdateHmailAccountResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | UpdateHmailAccount 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**404** | ResourceNotFoundError 404 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

