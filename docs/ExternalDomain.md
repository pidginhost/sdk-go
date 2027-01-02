# ExternalDomain

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Domain** | **string** |  | [readonly] 
**Status** | [**ExternalDomainStatusEnum**](ExternalDomainStatusEnum.md) |  | [readonly] 
**Nameservers** | **[]string** | Set exactly these at the domain&#39;s registrar. | [readonly] 
**TxtName** | **NullableString** | Name of the TXT record that also proves control. | [readonly] 
**TxtValue** | **NullableString** | Value of that TXT record. | [readonly] 
**EndsAt** | **NullableString** | When the domain is dropped if nothing changes. Null when it is in use. | [readonly] 

## Methods

### NewExternalDomain

`func NewExternalDomain(domain string, status ExternalDomainStatusEnum, nameservers []string, txtName NullableString, txtValue NullableString, endsAt NullableString, ) *ExternalDomain`

NewExternalDomain instantiates a new ExternalDomain object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewExternalDomainWithDefaults

`func NewExternalDomainWithDefaults() *ExternalDomain`

NewExternalDomainWithDefaults instantiates a new ExternalDomain object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDomain

`func (o *ExternalDomain) GetDomain() string`

GetDomain returns the Domain field if non-nil, zero value otherwise.

### GetDomainOk

`func (o *ExternalDomain) GetDomainOk() (*string, bool)`

GetDomainOk returns a tuple with the Domain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomain

`func (o *ExternalDomain) SetDomain(v string)`

SetDomain sets Domain field to given value.


### GetStatus

`func (o *ExternalDomain) GetStatus() ExternalDomainStatusEnum`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ExternalDomain) GetStatusOk() (*ExternalDomainStatusEnum, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ExternalDomain) SetStatus(v ExternalDomainStatusEnum)`

SetStatus sets Status field to given value.


### GetNameservers

`func (o *ExternalDomain) GetNameservers() []string`

GetNameservers returns the Nameservers field if non-nil, zero value otherwise.

### GetNameserversOk

`func (o *ExternalDomain) GetNameserversOk() (*[]string, bool)`

GetNameserversOk returns a tuple with the Nameservers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNameservers

`func (o *ExternalDomain) SetNameservers(v []string)`

SetNameservers sets Nameservers field to given value.


### GetTxtName

`func (o *ExternalDomain) GetTxtName() string`

GetTxtName returns the TxtName field if non-nil, zero value otherwise.

### GetTxtNameOk

`func (o *ExternalDomain) GetTxtNameOk() (*string, bool)`

GetTxtNameOk returns a tuple with the TxtName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTxtName

`func (o *ExternalDomain) SetTxtName(v string)`

SetTxtName sets TxtName field to given value.


### SetTxtNameNil

`func (o *ExternalDomain) SetTxtNameNil(b bool)`

 SetTxtNameNil sets the value for TxtName to be an explicit nil

### UnsetTxtName
`func (o *ExternalDomain) UnsetTxtName()`

UnsetTxtName ensures that no value is present for TxtName, not even an explicit nil
### GetTxtValue

`func (o *ExternalDomain) GetTxtValue() string`

GetTxtValue returns the TxtValue field if non-nil, zero value otherwise.

### GetTxtValueOk

`func (o *ExternalDomain) GetTxtValueOk() (*string, bool)`

GetTxtValueOk returns a tuple with the TxtValue field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTxtValue

`func (o *ExternalDomain) SetTxtValue(v string)`

SetTxtValue sets TxtValue field to given value.


### SetTxtValueNil

`func (o *ExternalDomain) SetTxtValueNil(b bool)`

 SetTxtValueNil sets the value for TxtValue to be an explicit nil

### UnsetTxtValue
`func (o *ExternalDomain) UnsetTxtValue()`

UnsetTxtValue ensures that no value is present for TxtValue, not even an explicit nil
### GetEndsAt

`func (o *ExternalDomain) GetEndsAt() string`

GetEndsAt returns the EndsAt field if non-nil, zero value otherwise.

### GetEndsAtOk

`func (o *ExternalDomain) GetEndsAtOk() (*string, bool)`

GetEndsAtOk returns a tuple with the EndsAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndsAt

`func (o *ExternalDomain) SetEndsAt(v string)`

SetEndsAt sets EndsAt field to given value.


### SetEndsAtNil

`func (o *ExternalDomain) SetEndsAtNil(b bool)`

 SetEndsAtNil sets the value for EndsAt to be an explicit nil

### UnsetEndsAt
`func (o *ExternalDomain) UnsetEndsAt()`

UnsetEndsAt ensures that no value is present for EndsAt, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


