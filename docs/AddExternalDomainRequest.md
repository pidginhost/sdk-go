# AddExternalDomainRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Domain** | **string** | The registered domain, without a subdomain. | 
**Ip** | Pointer to **NullableString** | IPv4 address for the zone&#39;s default records. Leave it out to start with an empty zone. | [optional] 

## Methods

### NewAddExternalDomainRequest

`func NewAddExternalDomainRequest(domain string, ) *AddExternalDomainRequest`

NewAddExternalDomainRequest instantiates a new AddExternalDomainRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAddExternalDomainRequestWithDefaults

`func NewAddExternalDomainRequestWithDefaults() *AddExternalDomainRequest`

NewAddExternalDomainRequestWithDefaults instantiates a new AddExternalDomainRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDomain

`func (o *AddExternalDomainRequest) GetDomain() string`

GetDomain returns the Domain field if non-nil, zero value otherwise.

### GetDomainOk

`func (o *AddExternalDomainRequest) GetDomainOk() (*string, bool)`

GetDomainOk returns a tuple with the Domain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomain

`func (o *AddExternalDomainRequest) SetDomain(v string)`

SetDomain sets Domain field to given value.


### GetIp

`func (o *AddExternalDomainRequest) GetIp() string`

GetIp returns the Ip field if non-nil, zero value otherwise.

### GetIpOk

`func (o *AddExternalDomainRequest) GetIpOk() (*string, bool)`

GetIpOk returns a tuple with the Ip field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIp

`func (o *AddExternalDomainRequest) SetIp(v string)`

SetIp sets Ip field to given value.

### HasIp

`func (o *AddExternalDomainRequest) HasIp() bool`

HasIp returns a boolean if a field has been set.

### SetIpNil

`func (o *AddExternalDomainRequest) SetIpNil(b bool)`

 SetIpNil sets the value for Ip to be an explicit nil

### UnsetIp
`func (o *AddExternalDomainRequest) UnsetIp()`

UnsetIp ensures that no value is present for Ip, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


