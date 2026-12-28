# \HostingAPI

All URIs are relative to *https://www.pidginhost.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**HostingHostingChangePasswordCreate**](HostingAPI.md#HostingHostingChangePasswordCreate) | **Post** /api/hosting/hosting/{id}/change-password/ | 
[**HostingHostingList**](HostingAPI.md#HostingHostingList) | **Get** /api/hosting/hosting/ | 
[**HostingHostingRetrieve**](HostingAPI.md#HostingHostingRetrieve) | **Get** /api/hosting/hosting/{id}/ | 
[**HostingHostingRevisionsRetrieve**](HostingAPI.md#HostingHostingRevisionsRetrieve) | **Get** /api/hosting/hosting/{id}/revisions/ | 
[**HostingHostingRevisionsUpdate**](HostingAPI.md#HostingHostingRevisionsUpdate) | **Put** /api/hosting/hosting/{id}/revisions/ | 
[**HostingHostingSitesCreate**](HostingAPI.md#HostingHostingSitesCreate) | **Post** /api/hosting/hosting/{id}/sites/ | 
[**HostingHostingSitesDeploysCreate**](HostingAPI.md#HostingHostingSitesDeploysCreate) | **Post** /api/hosting/hosting/{id}/sites/{domain}/deploys/ | 
[**HostingHostingSitesDeploysRetrieve**](HostingAPI.md#HostingHostingSitesDeploysRetrieve) | **Get** /api/hosting/hosting/{id}/sites/{domain}/deploys/{deploy_id}/ | 
[**HostingHostingSitesDestroy**](HostingAPI.md#HostingHostingSitesDestroy) | **Delete** /api/hosting/hosting/{id}/sites/{domain}/ | 
[**HostingHostingSitesInventoryCreate**](HostingAPI.md#HostingHostingSitesInventoryCreate) | **Post** /api/hosting/hosting/{id}/sites/{domain}/inventory/ | 
[**HostingHostingSitesList**](HostingAPI.md#HostingHostingSitesList) | **Get** /api/hosting/hosting/{id}/sites/ | 
[**HostingHostingSitesNamesCreate**](HostingAPI.md#HostingHostingSitesNamesCreate) | **Post** /api/hosting/hosting/{id}/sites/{domain}/names/ | 
[**HostingHostingSitesNamesDestroy**](HostingAPI.md#HostingHostingSitesNamesDestroy) | **Delete** /api/hosting/hosting/{id}/sites/{domain}/names/{name}/ | 
[**HostingHostingSitesNamesList**](HostingAPI.md#HostingHostingSitesNamesList) | **Get** /api/hosting/hosting/{id}/sites/{domain}/names/ | 
[**HostingHostingSitesNamesProveCreate**](HostingAPI.md#HostingHostingSitesNamesProveCreate) | **Post** /api/hosting/hosting/{id}/sites/{domain}/names/{name}/prove/ | 
[**HostingHostingSitesPartialUpdate**](HostingAPI.md#HostingHostingSitesPartialUpdate) | **Patch** /api/hosting/hosting/{id}/sites/{domain}/ | 
[**HostingHostingSitesReleasesActivateCreate**](HostingAPI.md#HostingHostingSitesReleasesActivateCreate) | **Post** /api/hosting/hosting/{id}/sites/{domain}/releases/{release_id}/activate/ | 
[**HostingHostingSitesReleasesDestroy**](HostingAPI.md#HostingHostingSitesReleasesDestroy) | **Delete** /api/hosting/hosting/{id}/sites/{domain}/releases/{release_id}/ | 
[**HostingHostingSitesReleasesList**](HostingAPI.md#HostingHostingSitesReleasesList) | **Get** /api/hosting/hosting/{id}/sites/{domain}/releases/ | 
[**HostingHostingSitesRetrieve**](HostingAPI.md#HostingHostingSitesRetrieve) | **Get** /api/hosting/hosting/{id}/sites/{domain}/ | 
[**HostingHostingSitesTokensCreate**](HostingAPI.md#HostingHostingSitesTokensCreate) | **Post** /api/hosting/hosting/{id}/sites/{domain}/tokens/ | 
[**HostingHostingSitesTokensDestroy**](HostingAPI.md#HostingHostingSitesTokensDestroy) | **Delete** /api/hosting/hosting/{id}/sites/{domain}/tokens/{token_id}/ | 
[**HostingHostingSitesTokensList**](HostingAPI.md#HostingHostingSitesTokensList) | **Get** /api/hosting/hosting/{id}/sites/{domain}/tokens/ | 
[**HostingHostingUpgradeOptionsRetrieve**](HostingAPI.md#HostingHostingUpgradeOptionsRetrieve) | **Get** /api/hosting/hosting/{id}/upgrade-options/ | 
[**HostingHostingUsageRetrieve**](HostingAPI.md#HostingHostingUsageRetrieve) | **Get** /api/hosting/hosting/{id}/usage/ | 



## HostingHostingChangePasswordCreate

> HostingChangePasswordResponse HostingHostingChangePasswordCreate(ctx, id).ChangePasswordRequest(changePasswordRequest).Execute()





### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/pidginhost/sdk-go"
)

func main() {
	id := int32(56) // int32 | A unique integer value identifying this service.
	changePasswordRequest := *openapiclient.NewChangePasswordRequest("Password_example") // ChangePasswordRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HostingAPI.HostingHostingChangePasswordCreate(context.Background(), id).ChangePasswordRequest(changePasswordRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostingAPI.HostingHostingChangePasswordCreate``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `HostingHostingChangePasswordCreate`: HostingChangePasswordResponse
	fmt.Fprintf(os.Stdout, "Response from `HostingAPI.HostingHostingChangePasswordCreate`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | A unique integer value identifying this service. | 

### Other Parameters

Other parameters are passed through a pointer to a apiHostingHostingChangePasswordCreateRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **changePasswordRequest** | [**ChangePasswordRequest**](ChangePasswordRequest.md) |  | 

### Return type

[**HostingChangePasswordResponse**](HostingChangePasswordResponse.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HostingHostingList

> PaginatedHostingServiceList HostingHostingList(ctx).Page(page).Type_(type_).Execute()





### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/pidginhost/sdk-go"
)

func main() {
	page := int32(56) // int32 | A page number within the paginated result set. (optional)
	type_ := "type__example" // string |  (optional) (default to "web")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HostingAPI.HostingHostingList(context.Background()).Page(page).Type_(type_).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostingAPI.HostingHostingList``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `HostingHostingList`: PaginatedHostingServiceList
	fmt.Fprintf(os.Stdout, "Response from `HostingAPI.HostingHostingList`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiHostingHostingListRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int32** | A page number within the paginated result set. | 
 **type_** | **string** |  | [default to &quot;web&quot;]

### Return type

[**PaginatedHostingServiceList**](PaginatedHostingServiceList.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HostingHostingRetrieve

> HostingService HostingHostingRetrieve(ctx, id).Execute()





### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/pidginhost/sdk-go"
)

func main() {
	id := int32(56) // int32 | A unique integer value identifying this service.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HostingAPI.HostingHostingRetrieve(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostingAPI.HostingHostingRetrieve``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `HostingHostingRetrieve`: HostingService
	fmt.Fprintf(os.Stdout, "Response from `HostingAPI.HostingHostingRetrieve`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | A unique integer value identifying this service. | 

### Other Parameters

Other parameters are passed through a pointer to a apiHostingHostingRetrieveRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**HostingService**](HostingService.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HostingHostingRevisionsRetrieve

> StaticRevisions HostingHostingRevisionsRetrieve(ctx, id).Execute()





### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/pidginhost/sdk-go"
)

func main() {
	id := int32(56) // int32 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HostingAPI.HostingHostingRevisionsRetrieve(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostingAPI.HostingHostingRevisionsRetrieve``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `HostingHostingRevisionsRetrieve`: StaticRevisions
	fmt.Fprintf(os.Stdout, "Response from `HostingAPI.HostingHostingRevisionsRetrieve`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiHostingHostingRevisionsRetrieveRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**StaticRevisions**](StaticRevisions.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HostingHostingRevisionsUpdate

> StaticRevisions HostingHostingRevisionsUpdate(ctx, id).ChangeStaticRevisionsRequest(changeStaticRevisionsRequest).Execute()





### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/pidginhost/sdk-go"
)

func main() {
	id := int32(56) // int32 | 
	changeStaticRevisionsRequest := *openapiclient.NewChangeStaticRevisionsRequest(false) // ChangeStaticRevisionsRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HostingAPI.HostingHostingRevisionsUpdate(context.Background(), id).ChangeStaticRevisionsRequest(changeStaticRevisionsRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostingAPI.HostingHostingRevisionsUpdate``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `HostingHostingRevisionsUpdate`: StaticRevisions
	fmt.Fprintf(os.Stdout, "Response from `HostingAPI.HostingHostingRevisionsUpdate`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiHostingHostingRevisionsUpdateRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **changeStaticRevisionsRequest** | [**ChangeStaticRevisionsRequest**](ChangeStaticRevisionsRequest.md) |  | 

### Return type

[**StaticRevisions**](StaticRevisions.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HostingHostingSitesCreate

> StaticSite HostingHostingSitesCreate(ctx, id).AddStaticSiteRequest(addStaticSiteRequest).Execute()





### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/pidginhost/sdk-go"
)

func main() {
	id := int32(56) // int32 | 
	addStaticSiteRequest := *openapiclient.NewAddStaticSiteRequest("Domain_example") // AddStaticSiteRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HostingAPI.HostingHostingSitesCreate(context.Background(), id).AddStaticSiteRequest(addStaticSiteRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostingAPI.HostingHostingSitesCreate``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `HostingHostingSitesCreate`: StaticSite
	fmt.Fprintf(os.Stdout, "Response from `HostingAPI.HostingHostingSitesCreate`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiHostingHostingSitesCreateRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **addStaticSiteRequest** | [**AddStaticSiteRequest**](AddStaticSiteRequest.md) |  | 

### Return type

[**StaticSite**](StaticSite.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HostingHostingSitesDeploysCreate

> StaticTicket HostingHostingSitesDeploysCreate(ctx, domain, id).OpenStaticDeployRequest(openStaticDeployRequest).Execute()





### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/pidginhost/sdk-go"
)

func main() {
	domain := "domain_example" // string | 
	id := int32(56) // int32 | 
	openStaticDeployRequest := *openapiclient.NewOpenStaticDeployRequest(int64(123), "Sha256_example") // OpenStaticDeployRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HostingAPI.HostingHostingSitesDeploysCreate(context.Background(), domain, id).OpenStaticDeployRequest(openStaticDeployRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostingAPI.HostingHostingSitesDeploysCreate``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `HostingHostingSitesDeploysCreate`: StaticTicket
	fmt.Fprintf(os.Stdout, "Response from `HostingAPI.HostingHostingSitesDeploysCreate`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**domain** | **string** |  | 
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiHostingHostingSitesDeploysCreateRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **openStaticDeployRequest** | [**OpenStaticDeployRequest**](OpenStaticDeployRequest.md) |  | 

### Return type

[**StaticTicket**](StaticTicket.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HostingHostingSitesDeploysRetrieve

> StaticDeploy HostingHostingSitesDeploysRetrieve(ctx, deployId, domain, id).Execute()





### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/pidginhost/sdk-go"
)

func main() {
	deployId := "deployId_example" // string | 
	domain := "domain_example" // string | 
	id := int32(56) // int32 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HostingAPI.HostingHostingSitesDeploysRetrieve(context.Background(), deployId, domain, id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostingAPI.HostingHostingSitesDeploysRetrieve``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `HostingHostingSitesDeploysRetrieve`: StaticDeploy
	fmt.Fprintf(os.Stdout, "Response from `HostingAPI.HostingHostingSitesDeploysRetrieve`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**deployId** | **string** |  | 
**domain** | **string** |  | 
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiHostingHostingSitesDeploysRetrieveRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------




### Return type

[**StaticDeploy**](StaticDeploy.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HostingHostingSitesDestroy

> HostingHostingSitesDestroy(ctx, domain, id).Execute()





### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/pidginhost/sdk-go"
)

func main() {
	domain := "domain_example" // string | 
	id := int32(56) // int32 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.HostingAPI.HostingHostingSitesDestroy(context.Background(), domain, id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostingAPI.HostingHostingSitesDestroy``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**domain** | **string** |  | 
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiHostingHostingSitesDestroyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

 (empty response body)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HostingHostingSitesInventoryCreate

> StaticInventory HostingHostingSitesInventoryCreate(ctx, domain, id).Execute()





### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/pidginhost/sdk-go"
)

func main() {
	domain := "domain_example" // string | 
	id := int32(56) // int32 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HostingAPI.HostingHostingSitesInventoryCreate(context.Background(), domain, id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostingAPI.HostingHostingSitesInventoryCreate``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `HostingHostingSitesInventoryCreate`: StaticInventory
	fmt.Fprintf(os.Stdout, "Response from `HostingAPI.HostingHostingSitesInventoryCreate`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**domain** | **string** |  | 
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiHostingHostingSitesInventoryCreateRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**StaticInventory**](StaticInventory.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HostingHostingSitesList

> StaticSiteList HostingHostingSitesList(ctx, id).Execute()





### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/pidginhost/sdk-go"
)

func main() {
	id := int32(56) // int32 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HostingAPI.HostingHostingSitesList(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostingAPI.HostingHostingSitesList``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `HostingHostingSitesList`: StaticSiteList
	fmt.Fprintf(os.Stdout, "Response from `HostingAPI.HostingHostingSitesList`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiHostingHostingSitesListRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**StaticSiteList**](StaticSiteList.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HostingHostingSitesNamesCreate

> StaticName HostingHostingSitesNamesCreate(ctx, domain, id).AddStaticNameRequest(addStaticNameRequest).Execute()





### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/pidginhost/sdk-go"
)

func main() {
	domain := "domain_example" // string | 
	id := int32(56) // int32 | 
	addStaticNameRequest := *openapiclient.NewAddStaticNameRequest("Name_example") // AddStaticNameRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HostingAPI.HostingHostingSitesNamesCreate(context.Background(), domain, id).AddStaticNameRequest(addStaticNameRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostingAPI.HostingHostingSitesNamesCreate``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `HostingHostingSitesNamesCreate`: StaticName
	fmt.Fprintf(os.Stdout, "Response from `HostingAPI.HostingHostingSitesNamesCreate`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**domain** | **string** |  | 
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiHostingHostingSitesNamesCreateRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **addStaticNameRequest** | [**AddStaticNameRequest**](AddStaticNameRequest.md) |  | 

### Return type

[**StaticName**](StaticName.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HostingHostingSitesNamesDestroy

> HostingHostingSitesNamesDestroy(ctx, domain, id, name).Execute()





### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/pidginhost/sdk-go"
)

func main() {
	domain := "domain_example" // string | 
	id := int32(56) // int32 | 
	name := "name_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.HostingAPI.HostingHostingSitesNamesDestroy(context.Background(), domain, id, name).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostingAPI.HostingHostingSitesNamesDestroy``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**domain** | **string** |  | 
**id** | **int32** |  | 
**name** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiHostingHostingSitesNamesDestroyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------




### Return type

 (empty response body)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HostingHostingSitesNamesList

> StaticNameList HostingHostingSitesNamesList(ctx, domain, id).Execute()





### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/pidginhost/sdk-go"
)

func main() {
	domain := "domain_example" // string | 
	id := int32(56) // int32 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HostingAPI.HostingHostingSitesNamesList(context.Background(), domain, id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostingAPI.HostingHostingSitesNamesList``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `HostingHostingSitesNamesList`: StaticNameList
	fmt.Fprintf(os.Stdout, "Response from `HostingAPI.HostingHostingSitesNamesList`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**domain** | **string** |  | 
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiHostingHostingSitesNamesListRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**StaticNameList**](StaticNameList.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HostingHostingSitesNamesProveCreate

> StaticName HostingHostingSitesNamesProveCreate(ctx, domain, id, name).Execute()





### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/pidginhost/sdk-go"
)

func main() {
	domain := "domain_example" // string | 
	id := int32(56) // int32 | 
	name := "name_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HostingAPI.HostingHostingSitesNamesProveCreate(context.Background(), domain, id, name).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostingAPI.HostingHostingSitesNamesProveCreate``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `HostingHostingSitesNamesProveCreate`: StaticName
	fmt.Fprintf(os.Stdout, "Response from `HostingAPI.HostingHostingSitesNamesProveCreate`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**domain** | **string** |  | 
**id** | **int32** |  | 
**name** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiHostingHostingSitesNamesProveCreateRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------




### Return type

[**StaticName**](StaticName.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HostingHostingSitesPartialUpdate

> StaticSite HostingHostingSitesPartialUpdate(ctx, domain, id).PatchedUpdateStaticSiteRequest(patchedUpdateStaticSiteRequest).Execute()





### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/pidginhost/sdk-go"
)

func main() {
	domain := "domain_example" // string | 
	id := int32(56) // int32 | 
	patchedUpdateStaticSiteRequest := *openapiclient.NewPatchedUpdateStaticSiteRequest() // PatchedUpdateStaticSiteRequest |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HostingAPI.HostingHostingSitesPartialUpdate(context.Background(), domain, id).PatchedUpdateStaticSiteRequest(patchedUpdateStaticSiteRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostingAPI.HostingHostingSitesPartialUpdate``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `HostingHostingSitesPartialUpdate`: StaticSite
	fmt.Fprintf(os.Stdout, "Response from `HostingAPI.HostingHostingSitesPartialUpdate`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**domain** | **string** |  | 
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiHostingHostingSitesPartialUpdateRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **patchedUpdateStaticSiteRequest** | [**PatchedUpdateStaticSiteRequest**](PatchedUpdateStaticSiteRequest.md) |  | 

### Return type

[**StaticSite**](StaticSite.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HostingHostingSitesReleasesActivateCreate

> HostingHostingSitesReleasesActivateCreate(ctx, domain, id, releaseId).ActivateStaticReleaseRequest(activateStaticReleaseRequest).Execute()





### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/pidginhost/sdk-go"
)

func main() {
	domain := "domain_example" // string | 
	id := int32(56) // int32 | 
	releaseId := "releaseId_example" // string | 
	activateStaticReleaseRequest := *openapiclient.NewActivateStaticReleaseRequest() // ActivateStaticReleaseRequest |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.HostingAPI.HostingHostingSitesReleasesActivateCreate(context.Background(), domain, id, releaseId).ActivateStaticReleaseRequest(activateStaticReleaseRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostingAPI.HostingHostingSitesReleasesActivateCreate``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**domain** | **string** |  | 
**id** | **int32** |  | 
**releaseId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiHostingHostingSitesReleasesActivateCreateRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



 **activateStaticReleaseRequest** | [**ActivateStaticReleaseRequest**](ActivateStaticReleaseRequest.md) |  | 

### Return type

 (empty response body)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HostingHostingSitesReleasesDestroy

> HostingHostingSitesReleasesDestroy(ctx, domain, id, releaseId).Execute()





### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/pidginhost/sdk-go"
)

func main() {
	domain := "domain_example" // string | 
	id := int32(56) // int32 | 
	releaseId := "releaseId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.HostingAPI.HostingHostingSitesReleasesDestroy(context.Background(), domain, id, releaseId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostingAPI.HostingHostingSitesReleasesDestroy``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**domain** | **string** |  | 
**id** | **int32** |  | 
**releaseId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiHostingHostingSitesReleasesDestroyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------




### Return type

 (empty response body)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HostingHostingSitesReleasesList

> StaticReleaseList HostingHostingSitesReleasesList(ctx, domain, id).Execute()





### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/pidginhost/sdk-go"
)

func main() {
	domain := "domain_example" // string | 
	id := int32(56) // int32 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HostingAPI.HostingHostingSitesReleasesList(context.Background(), domain, id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostingAPI.HostingHostingSitesReleasesList``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `HostingHostingSitesReleasesList`: StaticReleaseList
	fmt.Fprintf(os.Stdout, "Response from `HostingAPI.HostingHostingSitesReleasesList`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**domain** | **string** |  | 
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiHostingHostingSitesReleasesListRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**StaticReleaseList**](StaticReleaseList.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HostingHostingSitesRetrieve

> StaticSite HostingHostingSitesRetrieve(ctx, domain, id).Execute()





### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/pidginhost/sdk-go"
)

func main() {
	domain := "domain_example" // string | 
	id := int32(56) // int32 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HostingAPI.HostingHostingSitesRetrieve(context.Background(), domain, id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostingAPI.HostingHostingSitesRetrieve``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `HostingHostingSitesRetrieve`: StaticSite
	fmt.Fprintf(os.Stdout, "Response from `HostingAPI.HostingHostingSitesRetrieve`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**domain** | **string** |  | 
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiHostingHostingSitesRetrieveRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**StaticSite**](StaticSite.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HostingHostingSitesTokensCreate

> CreatedStaticToken HostingHostingSitesTokensCreate(ctx, domain, id).CreateStaticTokenRequest(createStaticTokenRequest).Execute()





### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	openapiclient "github.com/pidginhost/sdk-go"
)

func main() {
	domain := "domain_example" // string | 
	id := int32(56) // int32 | 
	createStaticTokenRequest := *openapiclient.NewCreateStaticTokenRequest("Name_example", time.Now()) // CreateStaticTokenRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HostingAPI.HostingHostingSitesTokensCreate(context.Background(), domain, id).CreateStaticTokenRequest(createStaticTokenRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostingAPI.HostingHostingSitesTokensCreate``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `HostingHostingSitesTokensCreate`: CreatedStaticToken
	fmt.Fprintf(os.Stdout, "Response from `HostingAPI.HostingHostingSitesTokensCreate`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**domain** | **string** |  | 
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiHostingHostingSitesTokensCreateRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **createStaticTokenRequest** | [**CreateStaticTokenRequest**](CreateStaticTokenRequest.md) |  | 

### Return type

[**CreatedStaticToken**](CreatedStaticToken.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HostingHostingSitesTokensDestroy

> HostingHostingSitesTokensDestroy(ctx, domain, id, tokenId).Execute()





### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/pidginhost/sdk-go"
)

func main() {
	domain := "domain_example" // string | 
	id := int32(56) // int32 | 
	tokenId := "tokenId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.HostingAPI.HostingHostingSitesTokensDestroy(context.Background(), domain, id, tokenId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostingAPI.HostingHostingSitesTokensDestroy``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**domain** | **string** |  | 
**id** | **int32** |  | 
**tokenId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiHostingHostingSitesTokensDestroyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------




### Return type

 (empty response body)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HostingHostingSitesTokensList

> StaticTokenList HostingHostingSitesTokensList(ctx, domain, id).Execute()





### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/pidginhost/sdk-go"
)

func main() {
	domain := "domain_example" // string | 
	id := int32(56) // int32 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HostingAPI.HostingHostingSitesTokensList(context.Background(), domain, id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostingAPI.HostingHostingSitesTokensList``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `HostingHostingSitesTokensList`: StaticTokenList
	fmt.Fprintf(os.Stdout, "Response from `HostingAPI.HostingHostingSitesTokensList`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**domain** | **string** |  | 
**id** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiHostingHostingSitesTokensListRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**StaticTokenList**](StaticTokenList.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HostingHostingUpgradeOptionsRetrieve

> HostingUpgradeOptions HostingHostingUpgradeOptionsRetrieve(ctx, id).Execute()





### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/pidginhost/sdk-go"
)

func main() {
	id := int32(56) // int32 | A unique integer value identifying this service.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HostingAPI.HostingHostingUpgradeOptionsRetrieve(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostingAPI.HostingHostingUpgradeOptionsRetrieve``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `HostingHostingUpgradeOptionsRetrieve`: HostingUpgradeOptions
	fmt.Fprintf(os.Stdout, "Response from `HostingAPI.HostingHostingUpgradeOptionsRetrieve`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | A unique integer value identifying this service. | 

### Other Parameters

Other parameters are passed through a pointer to a apiHostingHostingUpgradeOptionsRetrieveRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**HostingUpgradeOptions**](HostingUpgradeOptions.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HostingHostingUsageRetrieve

> HostingUsage HostingHostingUsageRetrieve(ctx, id).Execute()





### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/pidginhost/sdk-go"
)

func main() {
	id := int32(56) // int32 | A unique integer value identifying this service.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HostingAPI.HostingHostingUsageRetrieve(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostingAPI.HostingHostingUsageRetrieve``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `HostingHostingUsageRetrieve`: HostingUsage
	fmt.Fprintf(os.Stdout, "Response from `HostingAPI.HostingHostingUsageRetrieve`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | A unique integer value identifying this service. | 

### Other Parameters

Other parameters are passed through a pointer to a apiHostingHostingUsageRetrieveRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**HostingUsage**](HostingUsage.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

