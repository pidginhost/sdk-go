# DomainCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Domain** | **string** | Domain with tld, ex: example.com | 
**Nameservers** | **string** | List of 2-5 name-servers separated by comma. | 
**Years** | Pointer to **int32** |  | [optional] [default to 1]
**Contact** | [**DomainRegistrantRequest**](DomainRegistrantRequest.md) |  | 
**Technical** | [**DomainRegistrantRequest**](DomainRegistrantRequest.md) |  | 
**Admin** | [**DomainRegistrantRequest**](DomainRegistrantRequest.md) |  | 
**Billing** | [**DomainRegistrantRequest**](DomainRegistrantRequest.md) |  | 

## Methods

### NewDomainCreateRequest

`func NewDomainCreateRequest(domain string, nameservers string, contact DomainRegistrantRequest, technical DomainRegistrantRequest, admin DomainRegistrantRequest, billing DomainRegistrantRequest, ) *DomainCreateRequest`

NewDomainCreateRequest instantiates a new DomainCreateRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDomainCreateRequestWithDefaults

`func NewDomainCreateRequestWithDefaults() *DomainCreateRequest`

NewDomainCreateRequestWithDefaults instantiates a new DomainCreateRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDomain

`func (o *DomainCreateRequest) GetDomain() string`

GetDomain returns the Domain field if non-nil, zero value otherwise.

### GetDomainOk

`func (o *DomainCreateRequest) GetDomainOk() (*string, bool)`

GetDomainOk returns a tuple with the Domain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomain

`func (o *DomainCreateRequest) SetDomain(v string)`

SetDomain sets Domain field to given value.


### GetNameservers

`func (o *DomainCreateRequest) GetNameservers() string`

GetNameservers returns the Nameservers field if non-nil, zero value otherwise.

### GetNameserversOk

`func (o *DomainCreateRequest) GetNameserversOk() (*string, bool)`

GetNameserversOk returns a tuple with the Nameservers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNameservers

`func (o *DomainCreateRequest) SetNameservers(v string)`

SetNameservers sets Nameservers field to given value.


### GetYears

`func (o *DomainCreateRequest) GetYears() int32`

GetYears returns the Years field if non-nil, zero value otherwise.

### GetYearsOk

`func (o *DomainCreateRequest) GetYearsOk() (*int32, bool)`

GetYearsOk returns a tuple with the Years field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetYears

`func (o *DomainCreateRequest) SetYears(v int32)`

SetYears sets Years field to given value.

### HasYears

`func (o *DomainCreateRequest) HasYears() bool`

HasYears returns a boolean if a field has been set.

### GetContact

`func (o *DomainCreateRequest) GetContact() DomainRegistrantRequest`

GetContact returns the Contact field if non-nil, zero value otherwise.

### GetContactOk

`func (o *DomainCreateRequest) GetContactOk() (*DomainRegistrantRequest, bool)`

GetContactOk returns a tuple with the Contact field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContact

`func (o *DomainCreateRequest) SetContact(v DomainRegistrantRequest)`

SetContact sets Contact field to given value.


### GetTechnical

`func (o *DomainCreateRequest) GetTechnical() DomainRegistrantRequest`

GetTechnical returns the Technical field if non-nil, zero value otherwise.

### GetTechnicalOk

`func (o *DomainCreateRequest) GetTechnicalOk() (*DomainRegistrantRequest, bool)`

GetTechnicalOk returns a tuple with the Technical field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTechnical

`func (o *DomainCreateRequest) SetTechnical(v DomainRegistrantRequest)`

SetTechnical sets Technical field to given value.


### GetAdmin

`func (o *DomainCreateRequest) GetAdmin() DomainRegistrantRequest`

GetAdmin returns the Admin field if non-nil, zero value otherwise.

### GetAdminOk

`func (o *DomainCreateRequest) GetAdminOk() (*DomainRegistrantRequest, bool)`

GetAdminOk returns a tuple with the Admin field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdmin

`func (o *DomainCreateRequest) SetAdmin(v DomainRegistrantRequest)`

SetAdmin sets Admin field to given value.


### GetBilling

`func (o *DomainCreateRequest) GetBilling() DomainRegistrantRequest`

GetBilling returns the Billing field if non-nil, zero value otherwise.

### GetBillingOk

`func (o *DomainCreateRequest) GetBillingOk() (*DomainRegistrantRequest, bool)`

GetBillingOk returns a tuple with the Billing field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBilling

`func (o *DomainCreateRequest) SetBilling(v DomainRegistrantRequest)`

SetBilling sets Billing field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


