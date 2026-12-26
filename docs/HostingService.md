# HostingService

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Billing** | [**NullableResourceBilling**](ResourceBilling.md) |  | [readonly] 
**Type** | **string** |  | [readonly] 
**Panel** | **string** |  | [readonly] 
**Operations** | **[]string** |  | [readonly] 
**Hosting** | Pointer to [**ServiceHostingStatus**](ServiceHostingStatus.md) |  | [optional] 
**Id** | **int32** |  | [readonly] 
**Hostname** | **string** |  | [readonly] 
**Status** | [**ServiceStatusEnum**](ServiceStatusEnum.md) |  | [readonly] 
**Price** | **string** | Euro without TVA | [readonly] 
**NextInvoice** | **string** |  | [readonly] 
**Created** | **string** |  | [readonly] 
**BillingCycle** | **string** |  | [readonly] 
**PackageName** | **NullableString** |  | [readonly] 
**NodeUrl** | **NullableString** |  | [readonly] 
**Username** | **NullableString** |  | [readonly] 

## Methods

### NewHostingService

`func NewHostingService(billing NullableResourceBilling, type_ string, panel string, operations []string, id int32, hostname string, status ServiceStatusEnum, price string, nextInvoice string, created string, billingCycle string, packageName NullableString, nodeUrl NullableString, username NullableString, ) *HostingService`

NewHostingService instantiates a new HostingService object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewHostingServiceWithDefaults

`func NewHostingServiceWithDefaults() *HostingService`

NewHostingServiceWithDefaults instantiates a new HostingService object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBilling

`func (o *HostingService) GetBilling() ResourceBilling`

GetBilling returns the Billing field if non-nil, zero value otherwise.

### GetBillingOk

`func (o *HostingService) GetBillingOk() (*ResourceBilling, bool)`

GetBillingOk returns a tuple with the Billing field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBilling

`func (o *HostingService) SetBilling(v ResourceBilling)`

SetBilling sets Billing field to given value.


### SetBillingNil

`func (o *HostingService) SetBillingNil(b bool)`

 SetBillingNil sets the value for Billing to be an explicit nil

### UnsetBilling
`func (o *HostingService) UnsetBilling()`

UnsetBilling ensures that no value is present for Billing, not even an explicit nil
### GetType

`func (o *HostingService) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *HostingService) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *HostingService) SetType(v string)`

SetType sets Type field to given value.


### GetPanel

`func (o *HostingService) GetPanel() string`

GetPanel returns the Panel field if non-nil, zero value otherwise.

### GetPanelOk

`func (o *HostingService) GetPanelOk() (*string, bool)`

GetPanelOk returns a tuple with the Panel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPanel

`func (o *HostingService) SetPanel(v string)`

SetPanel sets Panel field to given value.


### GetOperations

`func (o *HostingService) GetOperations() []string`

GetOperations returns the Operations field if non-nil, zero value otherwise.

### GetOperationsOk

`func (o *HostingService) GetOperationsOk() (*[]string, bool)`

GetOperationsOk returns a tuple with the Operations field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOperations

`func (o *HostingService) SetOperations(v []string)`

SetOperations sets Operations field to given value.


### GetHosting

`func (o *HostingService) GetHosting() ServiceHostingStatus`

GetHosting returns the Hosting field if non-nil, zero value otherwise.

### GetHostingOk

`func (o *HostingService) GetHostingOk() (*ServiceHostingStatus, bool)`

GetHostingOk returns a tuple with the Hosting field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHosting

`func (o *HostingService) SetHosting(v ServiceHostingStatus)`

SetHosting sets Hosting field to given value.

### HasHosting

`func (o *HostingService) HasHosting() bool`

HasHosting returns a boolean if a field has been set.

### GetId

`func (o *HostingService) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *HostingService) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *HostingService) SetId(v int32)`

SetId sets Id field to given value.


### GetHostname

`func (o *HostingService) GetHostname() string`

GetHostname returns the Hostname field if non-nil, zero value otherwise.

### GetHostnameOk

`func (o *HostingService) GetHostnameOk() (*string, bool)`

GetHostnameOk returns a tuple with the Hostname field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHostname

`func (o *HostingService) SetHostname(v string)`

SetHostname sets Hostname field to given value.


### GetStatus

`func (o *HostingService) GetStatus() ServiceStatusEnum`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *HostingService) GetStatusOk() (*ServiceStatusEnum, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *HostingService) SetStatus(v ServiceStatusEnum)`

SetStatus sets Status field to given value.


### GetPrice

`func (o *HostingService) GetPrice() string`

GetPrice returns the Price field if non-nil, zero value otherwise.

### GetPriceOk

`func (o *HostingService) GetPriceOk() (*string, bool)`

GetPriceOk returns a tuple with the Price field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrice

`func (o *HostingService) SetPrice(v string)`

SetPrice sets Price field to given value.


### GetNextInvoice

`func (o *HostingService) GetNextInvoice() string`

GetNextInvoice returns the NextInvoice field if non-nil, zero value otherwise.

### GetNextInvoiceOk

`func (o *HostingService) GetNextInvoiceOk() (*string, bool)`

GetNextInvoiceOk returns a tuple with the NextInvoice field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextInvoice

`func (o *HostingService) SetNextInvoice(v string)`

SetNextInvoice sets NextInvoice field to given value.


### GetCreated

`func (o *HostingService) GetCreated() string`

GetCreated returns the Created field if non-nil, zero value otherwise.

### GetCreatedOk

`func (o *HostingService) GetCreatedOk() (*string, bool)`

GetCreatedOk returns a tuple with the Created field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreated

`func (o *HostingService) SetCreated(v string)`

SetCreated sets Created field to given value.


### GetBillingCycle

`func (o *HostingService) GetBillingCycle() string`

GetBillingCycle returns the BillingCycle field if non-nil, zero value otherwise.

### GetBillingCycleOk

`func (o *HostingService) GetBillingCycleOk() (*string, bool)`

GetBillingCycleOk returns a tuple with the BillingCycle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBillingCycle

`func (o *HostingService) SetBillingCycle(v string)`

SetBillingCycle sets BillingCycle field to given value.


### GetPackageName

`func (o *HostingService) GetPackageName() string`

GetPackageName returns the PackageName field if non-nil, zero value otherwise.

### GetPackageNameOk

`func (o *HostingService) GetPackageNameOk() (*string, bool)`

GetPackageNameOk returns a tuple with the PackageName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPackageName

`func (o *HostingService) SetPackageName(v string)`

SetPackageName sets PackageName field to given value.


### SetPackageNameNil

`func (o *HostingService) SetPackageNameNil(b bool)`

 SetPackageNameNil sets the value for PackageName to be an explicit nil

### UnsetPackageName
`func (o *HostingService) UnsetPackageName()`

UnsetPackageName ensures that no value is present for PackageName, not even an explicit nil
### GetNodeUrl

`func (o *HostingService) GetNodeUrl() string`

GetNodeUrl returns the NodeUrl field if non-nil, zero value otherwise.

### GetNodeUrlOk

`func (o *HostingService) GetNodeUrlOk() (*string, bool)`

GetNodeUrlOk returns a tuple with the NodeUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNodeUrl

`func (o *HostingService) SetNodeUrl(v string)`

SetNodeUrl sets NodeUrl field to given value.


### SetNodeUrlNil

`func (o *HostingService) SetNodeUrlNil(b bool)`

 SetNodeUrlNil sets the value for NodeUrl to be an explicit nil

### UnsetNodeUrl
`func (o *HostingService) UnsetNodeUrl()`

UnsetNodeUrl ensures that no value is present for NodeUrl, not even an explicit nil
### GetUsername

`func (o *HostingService) GetUsername() string`

GetUsername returns the Username field if non-nil, zero value otherwise.

### GetUsernameOk

`func (o *HostingService) GetUsernameOk() (*string, bool)`

GetUsernameOk returns a tuple with the Username field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsername

`func (o *HostingService) SetUsername(v string)`

SetUsername sets Username field to given value.


### SetUsernameNil

`func (o *HostingService) SetUsernameNil(b bool)`

 SetUsernameNil sets the value for Username to be an explicit nil

### UnsetUsername
`func (o *HostingService) UnsetUsername()`

UnsetUsername ensures that no value is present for Username, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


