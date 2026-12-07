# ha_sdk_python.HostingApi

All URIs are relative to *https://api.hostafrica.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**hosting_cron_list**](HostingApi.md#hosting_cron_list) | **POST** /hosting/list-crons | 
[**hosting_databases_create**](HostingApi.md#hosting_databases_create) | **POST** /hosting/create-database | 
[**hosting_databases_create_with_user**](HostingApi.md#hosting_databases_create_with_user) | **POST** /hosting/create-database-with-user | 
[**hosting_databases_get**](HostingApi.md#hosting_databases_get) | **POST** /hosting/get-database | 
[**hosting_databases_list**](HostingApi.md#hosting_databases_list) | **POST** /hosting/list-databases | 
[**hosting_db_user_create**](HostingApi.md#hosting_db_user_create) | **POST** /hosting/create-db-user | 
[**hosting_db_user_get**](HostingApi.md#hosting_db_user_get) | **POST** /hosting/get-db-user | 
[**hosting_db_user_list**](HostingApi.md#hosting_db_user_list) | **POST** /hosting/list-db-users | 
[**hosting_db_user_list_databases**](HostingApi.md#hosting_db_user_list_databases) | **POST** /hosting/list-db-user-databases | 
[**hosting_db_user_list_for_database**](HostingApi.md#hosting_db_user_list_for_database) | **POST** /hosting/list-db-users-for-database | 
[**hosting_filemanager_download**](HostingApi.md#hosting_filemanager_download) | **POST** /hosting/download-file | 
[**hosting_filemanager_list**](HostingApi.md#hosting_filemanager_list) | **POST** /hosting/list-files | 
[**hosting_filemanager_mkdir**](HostingApi.md#hosting_filemanager_mkdir) | **POST** /hosting/create-directory | 
[**hosting_filemanager_stat**](HostingApi.md#hosting_filemanager_stat) | **POST** /hosting/get-file-stat | 
[**hosting_filemanager_upload**](HostingApi.md#hosting_filemanager_upload) | **POST** /hosting/upload-file | 
[**hosting_pop_create**](HostingApi.md#hosting_pop_create) | **POST** /hosting/create-email | 
[**hosting_pop_list**](HostingApi.md#hosting_pop_list) | **POST** /hosting/list-emails | 
[**hosting_pop_modify**](HostingApi.md#hosting_pop_modify) | **POST** /hosting/update-email | 
[**hosting_pop_quota**](HostingApi.md#hosting_pop_quota) | **POST** /hosting/get-email-quota | 
[**hosting_session**](HostingApi.md#hosting_session) | **POST** /hosting/get-session | 
[**hosting_session_state**](HostingApi.md#hosting_session_state) | **POST** /hosting/get-session-state | 
[**hosting_session_user_config**](HostingApi.md#hosting_session_user_config) | **POST** /hosting/get-session-user-config | 
[**hosting_session_user_usage**](HostingApi.md#hosting_session_user_usage) | **POST** /hosting/get-session-user-usage | 
[**hosting_site_backup_create**](HostingApi.md#hosting_site_backup_create) | **POST** /hosting/create-site-backup | 
[**hosting_site_backup_list**](HostingApi.md#hosting_site_backup_list) | **POST** /hosting/list-site-backups | 
[**hosting_subdomain_create**](HostingApi.md#hosting_subdomain_create) | **POST** /hosting/create-subdomain | 
[**hosting_subdomain_list**](HostingApi.md#hosting_subdomain_list) | **POST** /hosting/list-subdomains | 
[**hosting_wordpress_locations**](HostingApi.md#hosting_wordpress_locations) | **POST** /hosting/list-wordpress-locations | 
[**hosting_wordpress_locations_location_id_config**](HostingApi.md#hosting_wordpress_locations_location_id_config) | **POST** /hosting/get-wordpress-config | 
[**hosting_wordpress_locations_location_id_options**](HostingApi.md#hosting_wordpress_locations_location_id_options) | **POST** /hosting/get-wordpress-options | 
[**hosting_wordpress_locations_location_id_users**](HostingApi.md#hosting_wordpress_locations_location_id_users) | **POST** /hosting/list-wordpress-users | 
[**hosting_wordpress_locations_location_id_wordpress**](HostingApi.md#hosting_wordpress_locations_location_id_wordpress) | **POST** /hosting/get-wordpress | 


# **hosting_cron_list**
> HostingCronListResponseContent hosting_cron_list(hosting_cron_list_request_content)

List cron jobs for the current user. Returns schedule fields and job ids only — command text is omitted (L5). ``PATH`` is stripped. Returns: dict: Sanitised API response (``jobs[]`` + ``MAILTO``). Args: service_id: Hosting service id to act on.

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.hosting_cron_list_request_content import HostingCronListRequestContent
from ha_sdk_python.models.hosting_cron_list_response_content import HostingCronListResponseContent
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
    api_instance = ha_sdk_python.HostingApi(api_client)
    hosting_cron_list_request_content = ha_sdk_python.HostingCronListRequestContent() # HostingCronListRequestContent | 

    try:
        api_response = api_instance.hosting_cron_list(hosting_cron_list_request_content)
        print("The response of HostingApi->hosting_cron_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_cron_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hosting_cron_list_request_content** | [**HostingCronListRequestContent**](HostingCronListRequestContent.md)|  | 

### Return type

[**HostingCronListResponseContent**](HostingCronListResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | HostingCronList 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_databases_create**
> HostingDatabasesCreateResponseContent hosting_databases_create(hosting_databases_create_request_content)

Create an empty MySQL database. Args: service_id: Hosting service id to act on. database (string): Database name (without username prefix if DA adds it) charset (string): Optional charset collation (string): Optional collation Returns: dict: API response from DirectAdmin.

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.hosting_databases_create_request_content import HostingDatabasesCreateRequestContent
from ha_sdk_python.models.hosting_databases_create_response_content import HostingDatabasesCreateResponseContent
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
    api_instance = ha_sdk_python.HostingApi(api_client)
    hosting_databases_create_request_content = ha_sdk_python.HostingDatabasesCreateRequestContent() # HostingDatabasesCreateRequestContent | 

    try:
        api_response = api_instance.hosting_databases_create(hosting_databases_create_request_content)
        print("The response of HostingApi->hosting_databases_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_databases_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hosting_databases_create_request_content** | [**HostingDatabasesCreateRequestContent**](HostingDatabasesCreateRequestContent.md)|  | 

### Return type

[**HostingDatabasesCreateResponseContent**](HostingDatabasesCreateResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | HostingDatabasesCreate 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_databases_create_with_user**
> HostingDatabasesCreateWithUserResponseContent hosting_databases_create_with_user(hosting_databases_create_with_user_request_content)

Create a MySQL database and user together. Success response omits address/unixSocket (L6). Without a password, the user gets a random one that is not returned and the user sets their own in the HostAfrica panel. Args: service_id: Hosting service id to act on. database (string): Database name dbuser (string): Optional DB username (defaults to database name) charset (string): Optional charset collation (string): Optional collation host_patterns (array): Optional host patterns (e.g. localhost, %) p

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.hosting_databases_create_with_user_request_content import HostingDatabasesCreateWithUserRequestContent
from ha_sdk_python.models.hosting_databases_create_with_user_response_content import HostingDatabasesCreateWithUserResponseContent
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
    api_instance = ha_sdk_python.HostingApi(api_client)
    hosting_databases_create_with_user_request_content = ha_sdk_python.HostingDatabasesCreateWithUserRequestContent() # HostingDatabasesCreateWithUserRequestContent | 

    try:
        api_response = api_instance.hosting_databases_create_with_user(hosting_databases_create_with_user_request_content)
        print("The response of HostingApi->hosting_databases_create_with_user:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_databases_create_with_user: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hosting_databases_create_with_user_request_content** | [**HostingDatabasesCreateWithUserRequestContent**](HostingDatabasesCreateWithUserRequestContent.md)|  | 

### Return type

[**HostingDatabasesCreateWithUserResponseContent**](HostingDatabasesCreateWithUserResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | HostingDatabasesCreateWithUser 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_databases_get**
> HostingDatabasesGetResponseContent hosting_databases_get(hosting_databases_get_request_content)

Get metadata for a single MySQL database. Args: service_id: Hosting service id to act on. database (string): Database name Returns: dict: API response from DirectAdmin.

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.hosting_databases_get_request_content import HostingDatabasesGetRequestContent
from ha_sdk_python.models.hosting_databases_get_response_content import HostingDatabasesGetResponseContent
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
    api_instance = ha_sdk_python.HostingApi(api_client)
    hosting_databases_get_request_content = ha_sdk_python.HostingDatabasesGetRequestContent() # HostingDatabasesGetRequestContent | 

    try:
        api_response = api_instance.hosting_databases_get(hosting_databases_get_request_content)
        print("The response of HostingApi->hosting_databases_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_databases_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hosting_databases_get_request_content** | [**HostingDatabasesGetRequestContent**](HostingDatabasesGetRequestContent.md)|  | 

### Return type

[**HostingDatabasesGetResponseContent**](HostingDatabasesGetResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | HostingDatabasesGet 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_databases_list**
> HostingDatabasesListResponseContent hosting_databases_list(hosting_databases_list_request_content)

List MySQL databases for the current user. Args: service_id: Hosting service id to act on. no_size (boolean): If true, skip computing database sizes Returns: dict: API response from DirectAdmin.

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.hosting_databases_list_request_content import HostingDatabasesListRequestContent
from ha_sdk_python.models.hosting_databases_list_response_content import HostingDatabasesListResponseContent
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
    api_instance = ha_sdk_python.HostingApi(api_client)
    hosting_databases_list_request_content = ha_sdk_python.HostingDatabasesListRequestContent() # HostingDatabasesListRequestContent | 

    try:
        api_response = api_instance.hosting_databases_list(hosting_databases_list_request_content)
        print("The response of HostingApi->hosting_databases_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_databases_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hosting_databases_list_request_content** | [**HostingDatabasesListRequestContent**](HostingDatabasesListRequestContent.md)|  | 

### Return type

[**HostingDatabasesListResponseContent**](HostingDatabasesListResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | HostingDatabasesList 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_db_user_create**
> HostingDbUserCreateResponseContent hosting_db_user_create(hosting_db_user_create_request_content)

Create a MySQL database user. Without a password, the user gets a random one that is not returned and the user sets their own in the HostAfrica panel. Args: service_id: Hosting service id to act on. dbuser (string): Database username host_patterns (array): Optional host patterns (localhost, %, IPs) Returns: dict: API response from DirectAdmin, plus a ``note`` when the password was generated.

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.hosting_db_user_create_request_content import HostingDbUserCreateRequestContent
from ha_sdk_python.models.hosting_db_user_create_response_content import HostingDbUserCreateResponseContent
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
    api_instance = ha_sdk_python.HostingApi(api_client)
    hosting_db_user_create_request_content = ha_sdk_python.HostingDbUserCreateRequestContent() # HostingDbUserCreateRequestContent | 

    try:
        api_response = api_instance.hosting_db_user_create(hosting_db_user_create_request_content)
        print("The response of HostingApi->hosting_db_user_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_db_user_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hosting_db_user_create_request_content** | [**HostingDbUserCreateRequestContent**](HostingDbUserCreateRequestContent.md)|  | 

### Return type

[**HostingDbUserCreateResponseContent**](HostingDbUserCreateResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | HostingDbUserCreate 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_db_user_get**
> HostingDbUserGetResponseContent hosting_db_user_get(hosting_db_user_get_request_content)

Get a single MySQL database user. Args: service_id: Hosting service id to act on. dbuser (string): Database username Returns: dict: API response from DirectAdmin.

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.hosting_db_user_get_request_content import HostingDbUserGetRequestContent
from ha_sdk_python.models.hosting_db_user_get_response_content import HostingDbUserGetResponseContent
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
    api_instance = ha_sdk_python.HostingApi(api_client)
    hosting_db_user_get_request_content = ha_sdk_python.HostingDbUserGetRequestContent() # HostingDbUserGetRequestContent | 

    try:
        api_response = api_instance.hosting_db_user_get(hosting_db_user_get_request_content)
        print("The response of HostingApi->hosting_db_user_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_db_user_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hosting_db_user_get_request_content** | [**HostingDbUserGetRequestContent**](HostingDbUserGetRequestContent.md)|  | 

### Return type

[**HostingDbUserGetResponseContent**](HostingDbUserGetResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | HostingDbUserGet 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_db_user_list**
> HostingDbUserListResponseContent hosting_db_user_list(hosting_db_user_list_request_content)

List MySQL database users for the current account. Args: service_id: Hosting service id to act on. include_temporary (boolean): Include temporary users Returns: dict: API response from DirectAdmin.

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.hosting_db_user_list_request_content import HostingDbUserListRequestContent
from ha_sdk_python.models.hosting_db_user_list_response_content import HostingDbUserListResponseContent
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
    api_instance = ha_sdk_python.HostingApi(api_client)
    hosting_db_user_list_request_content = ha_sdk_python.HostingDbUserListRequestContent() # HostingDbUserListRequestContent | 

    try:
        api_response = api_instance.hosting_db_user_list(hosting_db_user_list_request_content)
        print("The response of HostingApi->hosting_db_user_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_db_user_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hosting_db_user_list_request_content** | [**HostingDbUserListRequestContent**](HostingDbUserListRequestContent.md)|  | 

### Return type

[**HostingDbUserListResponseContent**](HostingDbUserListResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | HostingDbUserList 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_db_user_list_databases**
> HostingDbUserListDatabasesResponseContent hosting_db_user_list_databases(hosting_db_user_list_databases_request_content)

List databases a user can access. Args: service_id: Hosting service id to act on. dbuser (string): Database username Returns: dict: API response from DirectAdmin.

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.hosting_db_user_list_databases_request_content import HostingDbUserListDatabasesRequestContent
from ha_sdk_python.models.hosting_db_user_list_databases_response_content import HostingDbUserListDatabasesResponseContent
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
    api_instance = ha_sdk_python.HostingApi(api_client)
    hosting_db_user_list_databases_request_content = ha_sdk_python.HostingDbUserListDatabasesRequestContent() # HostingDbUserListDatabasesRequestContent | 

    try:
        api_response = api_instance.hosting_db_user_list_databases(hosting_db_user_list_databases_request_content)
        print("The response of HostingApi->hosting_db_user_list_databases:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_db_user_list_databases: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hosting_db_user_list_databases_request_content** | [**HostingDbUserListDatabasesRequestContent**](HostingDbUserListDatabasesRequestContent.md)|  | 

### Return type

[**HostingDbUserListDatabasesResponseContent**](HostingDbUserListDatabasesResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | HostingDbUserListDatabases 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_db_user_list_for_database**
> HostingDbUserListForDatabaseResponseContent hosting_db_user_list_for_database(hosting_db_user_list_for_database_request_content)

List users attached to a database. Args: service_id: Hosting service id to act on. database (string): Database name include_temporary (boolean): Include temporary users Returns: dict: API response from DirectAdmin.

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.hosting_db_user_list_for_database_request_content import HostingDbUserListForDatabaseRequestContent
from ha_sdk_python.models.hosting_db_user_list_for_database_response_content import HostingDbUserListForDatabaseResponseContent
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
    api_instance = ha_sdk_python.HostingApi(api_client)
    hosting_db_user_list_for_database_request_content = ha_sdk_python.HostingDbUserListForDatabaseRequestContent() # HostingDbUserListForDatabaseRequestContent | 

    try:
        api_response = api_instance.hosting_db_user_list_for_database(hosting_db_user_list_for_database_request_content)
        print("The response of HostingApi->hosting_db_user_list_for_database:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_db_user_list_for_database: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hosting_db_user_list_for_database_request_content** | [**HostingDbUserListForDatabaseRequestContent**](HostingDbUserListForDatabaseRequestContent.md)|  | 

### Return type

[**HostingDbUserListForDatabaseResponseContent**](HostingDbUserListForDatabaseResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | HostingDbUserListForDatabase 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_filemanager_download**
> HostingFilemanagerDownloadResponseContent hosting_filemanager_download(hosting_filemanager_download_request_content)

Read a site file inside public_html or private_html (including domains/<domain>/public_html), size-capped for MCP. Only HTML, CSS, JS, JSON, XML, SVG, text and Markdown files, PHP under wp-content/themes or wp-content/plugins, .htaccess, .user.ini, php.ini, error_log and debug.log can be read. Other PHP (web-root configs, includes, connection files) is panel only. Files elsewhere in the home directory, binary files, private keys, credential/config files and any text containing passwords, keys or

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.hosting_filemanager_download_request_content import HostingFilemanagerDownloadRequestContent
from ha_sdk_python.models.hosting_filemanager_download_response_content import HostingFilemanagerDownloadResponseContent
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
    api_instance = ha_sdk_python.HostingApi(api_client)
    hosting_filemanager_download_request_content = ha_sdk_python.HostingFilemanagerDownloadRequestContent() # HostingFilemanagerDownloadRequestContent | 

    try:
        api_response = api_instance.hosting_filemanager_download(hosting_filemanager_download_request_content)
        print("The response of HostingApi->hosting_filemanager_download:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_filemanager_download: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hosting_filemanager_download_request_content** | [**HostingFilemanagerDownloadRequestContent**](HostingFilemanagerDownloadRequestContent.md)|  | 

### Return type

[**HostingFilemanagerDownloadResponseContent**](HostingFilemanagerDownloadResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | HostingFilemanagerDownload 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_filemanager_list**
> HostingFilemanagerListResponseContent hosting_filemanager_list(hosting_filemanager_list_request_content)

List directory contents in the user's home-chrooted file manager. Args: service_id: Hosting service id to act on. path (string): Directory path relative to home (default '.') query (string): Optional name filter limit (integer): Optional max entries offset (integer): Optional offset for pagination Returns: dict: API response from DirectAdmin.

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.hosting_filemanager_list_request_content import HostingFilemanagerListRequestContent
from ha_sdk_python.models.hosting_filemanager_list_response_content import HostingFilemanagerListResponseContent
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
    api_instance = ha_sdk_python.HostingApi(api_client)
    hosting_filemanager_list_request_content = ha_sdk_python.HostingFilemanagerListRequestContent() # HostingFilemanagerListRequestContent | 

    try:
        api_response = api_instance.hosting_filemanager_list(hosting_filemanager_list_request_content)
        print("The response of HostingApi->hosting_filemanager_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_filemanager_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hosting_filemanager_list_request_content** | [**HostingFilemanagerListRequestContent**](HostingFilemanagerListRequestContent.md)|  | 

### Return type

[**HostingFilemanagerListResponseContent**](HostingFilemanagerListResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | HostingFilemanagerList 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_filemanager_mkdir**
> HostingFilemanagerMkdirResponseContent hosting_filemanager_mkdir(hosting_filemanager_mkdir_request_content)

Create a directory (including missing parents) inside public_html or private_html (including domains/<domain>/public_html). Args: service_id: Hosting service id to act on. path (string): Directory path relative to home Returns: dict: API response from DirectAdmin.

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.hosting_filemanager_mkdir_request_content import HostingFilemanagerMkdirRequestContent
from ha_sdk_python.models.hosting_filemanager_mkdir_response_content import HostingFilemanagerMkdirResponseContent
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
    api_instance = ha_sdk_python.HostingApi(api_client)
    hosting_filemanager_mkdir_request_content = ha_sdk_python.HostingFilemanagerMkdirRequestContent() # HostingFilemanagerMkdirRequestContent | 

    try:
        api_response = api_instance.hosting_filemanager_mkdir(hosting_filemanager_mkdir_request_content)
        print("The response of HostingApi->hosting_filemanager_mkdir:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_filemanager_mkdir: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hosting_filemanager_mkdir_request_content** | [**HostingFilemanagerMkdirRequestContent**](HostingFilemanagerMkdirRequestContent.md)|  | 

### Return type

[**HostingFilemanagerMkdirResponseContent**](HostingFilemanagerMkdirResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | HostingFilemanagerMkdir 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_filemanager_stat**
> HostingFilemanagerStatResponseContent hosting_filemanager_stat(hosting_filemanager_stat_request_content)

Get info about a file or directory inside public_html or private_html (including domains/<domain>/public_html). Args: service_id: Hosting service id to act on. path (string): Path relative to home Returns: dict: API response from DirectAdmin.

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.hosting_filemanager_stat_request_content import HostingFilemanagerStatRequestContent
from ha_sdk_python.models.hosting_filemanager_stat_response_content import HostingFilemanagerStatResponseContent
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
    api_instance = ha_sdk_python.HostingApi(api_client)
    hosting_filemanager_stat_request_content = ha_sdk_python.HostingFilemanagerStatRequestContent() # HostingFilemanagerStatRequestContent | 

    try:
        api_response = api_instance.hosting_filemanager_stat(hosting_filemanager_stat_request_content)
        print("The response of HostingApi->hosting_filemanager_stat:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_filemanager_stat: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hosting_filemanager_stat_request_content** | [**HostingFilemanagerStatRequestContent**](HostingFilemanagerStatRequestContent.md)|  | 

### Return type

[**HostingFilemanagerStatResponseContent**](HostingFilemanagerStatResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | HostingFilemanagerStat 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_filemanager_upload**
> HostingFilemanagerUploadResponseContent hosting_filemanager_upload(hosting_filemanager_upload_request_content)

Upload a new static site file (size-capped). Provide text content or base64. Only static files (HTML, CSS, JS, images, fonts, text, JSON, XML, PDF, audio/video) can be uploaded, and only into public_html or private_html (including domains/<domain>/public_html). Hidden files, scripts the server could run, PHP code, server-side includes, and directory-index names (index.*, default.*) are refused; the user uploads those in the HostAfrica panel. Existing files are never overwritten. Args: service_id

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.hosting_filemanager_upload_request_content import HostingFilemanagerUploadRequestContent
from ha_sdk_python.models.hosting_filemanager_upload_response_content import HostingFilemanagerUploadResponseContent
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
    api_instance = ha_sdk_python.HostingApi(api_client)
    hosting_filemanager_upload_request_content = ha_sdk_python.HostingFilemanagerUploadRequestContent() # HostingFilemanagerUploadRequestContent | 

    try:
        api_response = api_instance.hosting_filemanager_upload(hosting_filemanager_upload_request_content)
        print("The response of HostingApi->hosting_filemanager_upload:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_filemanager_upload: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hosting_filemanager_upload_request_content** | [**HostingFilemanagerUploadRequestContent**](HostingFilemanagerUploadRequestContent.md)|  | 

### Return type

[**HostingFilemanagerUploadResponseContent**](HostingFilemanagerUploadResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | HostingFilemanagerUpload 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_pop_create**
> HostingPopCreateResponseContent hosting_pop_create(hosting_pop_create_request_content)

Create an email (POP) account. Without a password, the account gets a random one that is not returned and the user sets their own in the HostAfrica panel. Reserved addresses (admin, administrator, webmaster, hostmaster, postmaster, abuse, root, security) can only be created in the HostAfrica panel. Args: service_id: Hosting service id to act on. domain (string): Domain name user (string): Local part of the email address quota (integer): Quota in megabytes; 0 for unlimited limit (integer): Option

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.hosting_pop_create_request_content import HostingPopCreateRequestContent
from ha_sdk_python.models.hosting_pop_create_response_content import HostingPopCreateResponseContent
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
    api_instance = ha_sdk_python.HostingApi(api_client)
    hosting_pop_create_request_content = ha_sdk_python.HostingPopCreateRequestContent() # HostingPopCreateRequestContent | 

    try:
        api_response = api_instance.hosting_pop_create(hosting_pop_create_request_content)
        print("The response of HostingApi->hosting_pop_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_pop_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hosting_pop_create_request_content** | [**HostingPopCreateRequestContent**](HostingPopCreateRequestContent.md)|  | 

### Return type

[**HostingPopCreateResponseContent**](HostingPopCreateResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | HostingPopCreate 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_pop_list**
> HostingPopListResponseContent hosting_pop_list(hosting_pop_list_request_content)

List email (POP) accounts for a domain. Args: service_id: Hosting service id to act on. domain (string): Domain name (e.g. example.com) full (boolean): If true, return full_list with quota/usage; otherwise names only Returns: dict: Structured account list (full_list) or API response from DirectAdmin.

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.hosting_pop_list_request_content import HostingPopListRequestContent
from ha_sdk_python.models.hosting_pop_list_response_content import HostingPopListResponseContent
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
    api_instance = ha_sdk_python.HostingApi(api_client)
    hosting_pop_list_request_content = ha_sdk_python.HostingPopListRequestContent() # HostingPopListRequestContent | 

    try:
        api_response = api_instance.hosting_pop_list(hosting_pop_list_request_content)
        print("The response of HostingApi->hosting_pop_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_pop_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hosting_pop_list_request_content** | [**HostingPopListRequestContent**](HostingPopListRequestContent.md)|  | 

### Return type

[**HostingPopListResponseContent**](HostingPopListResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | HostingPopList 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_pop_modify**
> HostingPopModifyResponseContent hosting_pop_modify(hosting_pop_modify_request_content)

Modify an email account quota or send limit. DirectAdmin requires the quota on every change. To change only the send limit, pass the account's current quota from api_pop_list ('unlimited' there means 0). Password changes and renames are not available here; the user does both in the HostAfrica panel (S36). Args: service_id: Hosting service id to act on. domain (string): Domain name user (string): Local part quota (string): Quota in megabytes; 0 for unlimited limit (integer): Optional daily send l

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.hosting_pop_modify_request_content import HostingPopModifyRequestContent
from ha_sdk_python.models.hosting_pop_modify_response_content import HostingPopModifyResponseContent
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
    api_instance = ha_sdk_python.HostingApi(api_client)
    hosting_pop_modify_request_content = ha_sdk_python.HostingPopModifyRequestContent() # HostingPopModifyRequestContent | 

    try:
        api_response = api_instance.hosting_pop_modify(hosting_pop_modify_request_content)
        print("The response of HostingApi->hosting_pop_modify:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_pop_modify: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hosting_pop_modify_request_content** | [**HostingPopModifyRequestContent**](HostingPopModifyRequestContent.md)|  | 

### Return type

[**HostingPopModifyResponseContent**](HostingPopModifyResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | HostingPopModify 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_pop_quota**
> HostingPopQuotaResponseContent hosting_pop_quota(hosting_pop_quota_request_content)

Get detailed quota usage for a single email account. Args: service_id: Hosting service id to act on. domain (string): Domain name user (string): Local part of the email address (e.g. bob for bob@domain) Returns: dict: API response from DirectAdmin.

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.hosting_pop_quota_request_content import HostingPopQuotaRequestContent
from ha_sdk_python.models.hosting_pop_quota_response_content import HostingPopQuotaResponseContent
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
    api_instance = ha_sdk_python.HostingApi(api_client)
    hosting_pop_quota_request_content = ha_sdk_python.HostingPopQuotaRequestContent() # HostingPopQuotaRequestContent | 

    try:
        api_response = api_instance.hosting_pop_quota(hosting_pop_quota_request_content)
        print("The response of HostingApi->hosting_pop_quota:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_pop_quota: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hosting_pop_quota_request_content** | [**HostingPopQuotaRequestContent**](HostingPopQuotaRequestContent.md)|  | 

### Return type

[**HostingPopQuotaResponseContent**](HostingPopQuotaResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | HostingPopQuota 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_session**
> HostingSessionResponseContent hosting_session(hosting_session_request_content)

Get current session info (username, role, and selected domain only). Returns: dict: Sanitised API response from DirectAdmin. Args: service_id: Hosting service id to act on.

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.hosting_session_request_content import HostingSessionRequestContent
from ha_sdk_python.models.hosting_session_response_content import HostingSessionResponseContent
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
    api_instance = ha_sdk_python.HostingApi(api_client)
    hosting_session_request_content = ha_sdk_python.HostingSessionRequestContent() # HostingSessionRequestContent | 

    try:
        api_response = api_instance.hosting_session(hosting_session_request_content)
        print("The response of HostingApi->hosting_session:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_session: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hosting_session_request_content** | [**HostingSessionRequestContent**](HostingSessionRequestContent.md)|  | 

### Return type

[**HostingSessionResponseContent**](HostingSessionResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | HostingSession 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_session_state**
> HostingSessionStateResponseContent hosting_session_state(hosting_session_state_request_content)

Get server state (username, domain, and message/ticket counts only). Returns: dict: Sanitised API response from DirectAdmin. Args: service_id: Hosting service id to act on.

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.hosting_session_state_request_content import HostingSessionStateRequestContent
from ha_sdk_python.models.hosting_session_state_response_content import HostingSessionStateResponseContent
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
    api_instance = ha_sdk_python.HostingApi(api_client)
    hosting_session_state_request_content = ha_sdk_python.HostingSessionStateRequestContent() # HostingSessionStateRequestContent | 

    try:
        api_response = api_instance.hosting_session_state(hosting_session_state_request_content)
        print("The response of HostingApi->hosting_session_state:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_session_state: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hosting_session_state_request_content** | [**HostingSessionStateRequestContent**](HostingSessionStateRequestContent.md)|  | 

### Return type

[**HostingSessionStateResponseContent**](HostingSessionStateResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | HostingSessionState 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_session_user_config**
> HostingSessionUserConfigResponseContent hosting_session_user_config(hosting_session_user_config_request_content)

Current user config (identity, feature flags, and resource limits only). Returns: dict: Sanitised API response from DirectAdmin. Args: service_id: Hosting service id to act on.

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.hosting_session_user_config_request_content import HostingSessionUserConfigRequestContent
from ha_sdk_python.models.hosting_session_user_config_response_content import HostingSessionUserConfigResponseContent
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
    api_instance = ha_sdk_python.HostingApi(api_client)
    hosting_session_user_config_request_content = ha_sdk_python.HostingSessionUserConfigRequestContent() # HostingSessionUserConfigRequestContent | 

    try:
        api_response = api_instance.hosting_session_user_config(hosting_session_user_config_request_content)
        print("The response of HostingApi->hosting_session_user_config:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_session_user_config: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hosting_session_user_config_request_content** | [**HostingSessionUserConfigRequestContent**](HostingSessionUserConfigRequestContent.md)|  | 

### Return type

[**HostingSessionUserConfigResponseContent**](HostingSessionUserConfigResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | HostingSessionUserConfig 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_session_user_usage**
> HostingSessionUserUsageResponseContent hosting_session_user_usage(hosting_session_user_usage_request_content)

Get user's usage (quota and limit counters only). Returns: dict: Sanitised API response from DirectAdmin. Args: service_id: Hosting service id to act on.

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.hosting_session_user_usage_request_content import HostingSessionUserUsageRequestContent
from ha_sdk_python.models.hosting_session_user_usage_response_content import HostingSessionUserUsageResponseContent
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
    api_instance = ha_sdk_python.HostingApi(api_client)
    hosting_session_user_usage_request_content = ha_sdk_python.HostingSessionUserUsageRequestContent() # HostingSessionUserUsageRequestContent | 

    try:
        api_response = api_instance.hosting_session_user_usage(hosting_session_user_usage_request_content)
        print("The response of HostingApi->hosting_session_user_usage:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_session_user_usage: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hosting_session_user_usage_request_content** | [**HostingSessionUserUsageRequestContent**](HostingSessionUserUsageRequestContent.md)|  | 

### Return type

[**HostingSessionUserUsageResponseContent**](HostingSessionUserUsageResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | HostingSessionUserUsage 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_site_backup_create**
> HostingSiteBackupCreateResponseContent hosting_site_backup_create(hosting_site_backup_create_request_content)

Create a site backup (at most once per 15 minutes per service). Args: service_id: Hosting service id to act on. domain (string): Domain (required by DA) items (array): Backup components to include (domain, subdomain, email, forwarder, autoresponder, vacation, list, emailsettings, ftp, ftpsettings, database). Defaults to all. Returns: dict: API response from DirectAdmin.

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.hosting_site_backup_create_request_content import HostingSiteBackupCreateRequestContent
from ha_sdk_python.models.hosting_site_backup_create_response_content import HostingSiteBackupCreateResponseContent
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
    api_instance = ha_sdk_python.HostingApi(api_client)
    hosting_site_backup_create_request_content = ha_sdk_python.HostingSiteBackupCreateRequestContent() # HostingSiteBackupCreateRequestContent | 

    try:
        api_response = api_instance.hosting_site_backup_create(hosting_site_backup_create_request_content)
        print("The response of HostingApi->hosting_site_backup_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_site_backup_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hosting_site_backup_create_request_content** | [**HostingSiteBackupCreateRequestContent**](HostingSiteBackupCreateRequestContent.md)|  | 

### Return type

[**HostingSiteBackupCreateResponseContent**](HostingSiteBackupCreateResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | HostingSiteBackupCreate 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_site_backup_list**
> HostingSiteBackupListResponseContent hosting_site_backup_list(hosting_site_backup_list_request_content)

List available site backup files for the user. Args: service_id: Hosting service id to act on. domain (string): Domain (required by DA; does not filter the file list) Returns: dict: API response from DirectAdmin.

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.hosting_site_backup_list_request_content import HostingSiteBackupListRequestContent
from ha_sdk_python.models.hosting_site_backup_list_response_content import HostingSiteBackupListResponseContent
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
    api_instance = ha_sdk_python.HostingApi(api_client)
    hosting_site_backup_list_request_content = ha_sdk_python.HostingSiteBackupListRequestContent() # HostingSiteBackupListRequestContent | 

    try:
        api_response = api_instance.hosting_site_backup_list(hosting_site_backup_list_request_content)
        print("The response of HostingApi->hosting_site_backup_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_site_backup_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hosting_site_backup_list_request_content** | [**HostingSiteBackupListRequestContent**](HostingSiteBackupListRequestContent.md)|  | 

### Return type

[**HostingSiteBackupListResponseContent**](HostingSiteBackupListResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | HostingSiteBackupList 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_subdomain_create**
> HostingSubdomainCreateResponseContent hosting_subdomain_create(hosting_subdomain_create_request_content)

Create a subdomain. Args: service_id: Hosting service id to act on. domain (string): Parent domain (e.g. example.com) subdomain (string): Subdomain label only (e.g. www, blog) Returns: dict: API response from DirectAdmin.

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.hosting_subdomain_create_request_content import HostingSubdomainCreateRequestContent
from ha_sdk_python.models.hosting_subdomain_create_response_content import HostingSubdomainCreateResponseContent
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
    api_instance = ha_sdk_python.HostingApi(api_client)
    hosting_subdomain_create_request_content = ha_sdk_python.HostingSubdomainCreateRequestContent() # HostingSubdomainCreateRequestContent | 

    try:
        api_response = api_instance.hosting_subdomain_create(hosting_subdomain_create_request_content)
        print("The response of HostingApi->hosting_subdomain_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_subdomain_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hosting_subdomain_create_request_content** | [**HostingSubdomainCreateRequestContent**](HostingSubdomainCreateRequestContent.md)|  | 

### Return type

[**HostingSubdomainCreateResponseContent**](HostingSubdomainCreateResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | HostingSubdomainCreate 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_subdomain_list**
> HostingSubdomainListResponseContent hosting_subdomain_list(hosting_subdomain_list_request_content)

List subdomains of one domain on this service. There is no 'all domains' listing; call once per domain (domains come from api_session / api_session_state ``selectedDomain``). Args: service_id: Hosting service id to act on. domain (string): Parent domain on this service (e.g. example.com) Returns: dict: API response from DirectAdmin.

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.hosting_subdomain_list_request_content import HostingSubdomainListRequestContent
from ha_sdk_python.models.hosting_subdomain_list_response_content import HostingSubdomainListResponseContent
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
    api_instance = ha_sdk_python.HostingApi(api_client)
    hosting_subdomain_list_request_content = ha_sdk_python.HostingSubdomainListRequestContent() # HostingSubdomainListRequestContent | 

    try:
        api_response = api_instance.hosting_subdomain_list(hosting_subdomain_list_request_content)
        print("The response of HostingApi->hosting_subdomain_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_subdomain_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hosting_subdomain_list_request_content** | [**HostingSubdomainListRequestContent**](HostingSubdomainListRequestContent.md)|  | 

### Return type

[**HostingSubdomainListResponseContent**](HostingSubdomainListResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | HostingSubdomainList 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_wordpress_locations**
> HostingWordpressLocationsResponseContent hosting_wordpress_locations(hosting_wordpress_locations_request_content)

Returns list of known wordpress installations and potential installation locations. Args: service_id: Hosting service id to act on. domain (string): Filter locations by domain name, sub-domains are not accepted Returns: dict: Sanitised API response from DirectAdmin.

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.hosting_wordpress_locations_request_content import HostingWordpressLocationsRequestContent
from ha_sdk_python.models.hosting_wordpress_locations_response_content import HostingWordpressLocationsResponseContent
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
    api_instance = ha_sdk_python.HostingApi(api_client)
    hosting_wordpress_locations_request_content = ha_sdk_python.HostingWordpressLocationsRequestContent() # HostingWordpressLocationsRequestContent | 

    try:
        api_response = api_instance.hosting_wordpress_locations(hosting_wordpress_locations_request_content)
        print("The response of HostingApi->hosting_wordpress_locations:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_wordpress_locations: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hosting_wordpress_locations_request_content** | [**HostingWordpressLocationsRequestContent**](HostingWordpressLocationsRequestContent.md)|  | 

### Return type

[**HostingWordpressLocationsResponseContent**](HostingWordpressLocationsResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | HostingWordpressLocations 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_wordpress_locations_location_id_config**
> HostingWordpressLocationsLocationIdConfigResponseContent hosting_wordpress_locations_location_id_config(hosting_wordpress_locations_location_id_config_request_content)

Retrieve wordpress database configuration for a single installation. Returns database name and table prefix only — never passwords or host/user (L9/S7). Args: service_id: Hosting service id to act on. location_id (string): WordPress location ID Returns: dict: Sanitised API response from DirectAdmin.

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.hosting_wordpress_locations_location_id_config_request_content import HostingWordpressLocationsLocationIdConfigRequestContent
from ha_sdk_python.models.hosting_wordpress_locations_location_id_config_response_content import HostingWordpressLocationsLocationIdConfigResponseContent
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
    api_instance = ha_sdk_python.HostingApi(api_client)
    hosting_wordpress_locations_location_id_config_request_content = ha_sdk_python.HostingWordpressLocationsLocationIdConfigRequestContent() # HostingWordpressLocationsLocationIdConfigRequestContent | 

    try:
        api_response = api_instance.hosting_wordpress_locations_location_id_config(hosting_wordpress_locations_location_id_config_request_content)
        print("The response of HostingApi->hosting_wordpress_locations_location_id_config:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_wordpress_locations_location_id_config: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hosting_wordpress_locations_location_id_config_request_content** | [**HostingWordpressLocationsLocationIdConfigRequestContent**](HostingWordpressLocationsLocationIdConfigRequestContent.md)|  | 

### Return type

[**HostingWordpressLocationsLocationIdConfigResponseContent**](HostingWordpressLocationsLocationIdConfigResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | HostingWordpressLocationsLocationIdConfig 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_wordpress_locations_location_id_options**
> HostingWordpressLocationsLocationIdOptionsResponseContent hosting_wordpress_locations_location_id_options(hosting_wordpress_locations_location_id_options_request_content)

Retrieve selected wordpress options for a single installation. Returns a small allowlist (blogname, siteurl, home, template, stylesheet) — not the full wp_options dump (L9). Args: service_id: Hosting service id to act on. location_id (string): WordPress location ID Returns: dict: Sanitised API response from DirectAdmin.

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.hosting_wordpress_locations_location_id_options_request_content import HostingWordpressLocationsLocationIdOptionsRequestContent
from ha_sdk_python.models.hosting_wordpress_locations_location_id_options_response_content import HostingWordpressLocationsLocationIdOptionsResponseContent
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
    api_instance = ha_sdk_python.HostingApi(api_client)
    hosting_wordpress_locations_location_id_options_request_content = ha_sdk_python.HostingWordpressLocationsLocationIdOptionsRequestContent() # HostingWordpressLocationsLocationIdOptionsRequestContent | 

    try:
        api_response = api_instance.hosting_wordpress_locations_location_id_options(hosting_wordpress_locations_location_id_options_request_content)
        print("The response of HostingApi->hosting_wordpress_locations_location_id_options:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_wordpress_locations_location_id_options: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hosting_wordpress_locations_location_id_options_request_content** | [**HostingWordpressLocationsLocationIdOptionsRequestContent**](HostingWordpressLocationsLocationIdOptionsRequestContent.md)|  | 

### Return type

[**HostingWordpressLocationsLocationIdOptionsResponseContent**](HostingWordpressLocationsLocationIdOptionsResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | HostingWordpressLocationsLocationIdOptions 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_wordpress_locations_location_id_users**
> HostingWordpressLocationsLocationIdUsersResponseContent hosting_wordpress_locations_location_id_users(hosting_wordpress_locations_location_id_users_request_content)

Retrieve wordpress user accounts (id, login, roles only — no email/PII). Args: service_id: Hosting service id to act on. location_id (string): WordPress location ID Returns: dict: Sanitised API response from DirectAdmin.

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.hosting_wordpress_locations_location_id_users_request_content import HostingWordpressLocationsLocationIdUsersRequestContent
from ha_sdk_python.models.hosting_wordpress_locations_location_id_users_response_content import HostingWordpressLocationsLocationIdUsersResponseContent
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
    api_instance = ha_sdk_python.HostingApi(api_client)
    hosting_wordpress_locations_location_id_users_request_content = ha_sdk_python.HostingWordpressLocationsLocationIdUsersRequestContent() # HostingWordpressLocationsLocationIdUsersRequestContent | 

    try:
        api_response = api_instance.hosting_wordpress_locations_location_id_users(hosting_wordpress_locations_location_id_users_request_content)
        print("The response of HostingApi->hosting_wordpress_locations_location_id_users:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_wordpress_locations_location_id_users: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hosting_wordpress_locations_location_id_users_request_content** | [**HostingWordpressLocationsLocationIdUsersRequestContent**](HostingWordpressLocationsLocationIdUsersRequestContent.md)|  | 

### Return type

[**HostingWordpressLocationsLocationIdUsersResponseContent**](HostingWordpressLocationsLocationIdUsersResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | HostingWordpressLocationsLocationIdUsers 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_wordpress_locations_location_id_wordpress**
> HostingWordpressLocationsLocationIdWordpressResponseContent hosting_wordpress_locations_location_id_wordpress(hosting_wordpress_locations_location_id_wordpress_request_content)

Retrieve information about a single WordPress installation (public metadata only). Args: service_id: Hosting service id to act on. location_id (string): WordPress location ID Returns: dict: Sanitised API response from DirectAdmin.

### Example

* Bearer Authentication (BearerAuth):

```python
import ha_sdk_python
from ha_sdk_python.models.hosting_wordpress_locations_location_id_wordpress_request_content import HostingWordpressLocationsLocationIdWordpressRequestContent
from ha_sdk_python.models.hosting_wordpress_locations_location_id_wordpress_response_content import HostingWordpressLocationsLocationIdWordpressResponseContent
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
    api_instance = ha_sdk_python.HostingApi(api_client)
    hosting_wordpress_locations_location_id_wordpress_request_content = ha_sdk_python.HostingWordpressLocationsLocationIdWordpressRequestContent() # HostingWordpressLocationsLocationIdWordpressRequestContent | 

    try:
        api_response = api_instance.hosting_wordpress_locations_location_id_wordpress(hosting_wordpress_locations_location_id_wordpress_request_content)
        print("The response of HostingApi->hosting_wordpress_locations_location_id_wordpress:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_wordpress_locations_location_id_wordpress: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hosting_wordpress_locations_location_id_wordpress_request_content** | [**HostingWordpressLocationsLocationIdWordpressRequestContent**](HostingWordpressLocationsLocationIdWordpressRequestContent.md)|  | 

### Return type

[**HostingWordpressLocationsLocationIdWordpressResponseContent**](HostingWordpressLocationsLocationIdWordpressResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | HostingWordpressLocationsLocationIdWordpress 200 response |  -  |
**400** | BadRequestError 400 response |  -  |
**401** | UnauthorizedError 401 response |  -  |
**403** | ForbiddenError 403 response |  -  |
**422** | ValidationError 422 response |  -  |
**429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
**500** | InternalServiceError 500 response |  -  |
**503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

