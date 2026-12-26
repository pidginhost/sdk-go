# StaticSite

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Hosting** | [**StaticHostingStatus**](StaticHostingStatus.md) |  | 
**Domain** | **string** |  | 
**Names** | **[]string** |  | 
**State** | **string** |  | 
**Spa** | **string** |  | 
**SpaFromFile** | **bool** |  | 
**Canonical** | **NullableString** |  | 
**LiveRelease** | **NullableString** |  | 
**CertificateExpiresAt** | **NullableString** |  | 

## Methods

### NewStaticSite

`func NewStaticSite(hosting StaticHostingStatus, domain string, names []string, state string, spa string, spaFromFile bool, canonical NullableString, liveRelease NullableString, certificateExpiresAt NullableString, ) *StaticSite`

NewStaticSite instantiates a new StaticSite object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStaticSiteWithDefaults

`func NewStaticSiteWithDefaults() *StaticSite`

NewStaticSiteWithDefaults instantiates a new StaticSite object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetHosting

`func (o *StaticSite) GetHosting() StaticHostingStatus`

GetHosting returns the Hosting field if non-nil, zero value otherwise.

### GetHostingOk

`func (o *StaticSite) GetHostingOk() (*StaticHostingStatus, bool)`

GetHostingOk returns a tuple with the Hosting field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHosting

`func (o *StaticSite) SetHosting(v StaticHostingStatus)`

SetHosting sets Hosting field to given value.


### GetDomain

`func (o *StaticSite) GetDomain() string`

GetDomain returns the Domain field if non-nil, zero value otherwise.

### GetDomainOk

`func (o *StaticSite) GetDomainOk() (*string, bool)`

GetDomainOk returns a tuple with the Domain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomain

`func (o *StaticSite) SetDomain(v string)`

SetDomain sets Domain field to given value.


### GetNames

`func (o *StaticSite) GetNames() []string`

GetNames returns the Names field if non-nil, zero value otherwise.

### GetNamesOk

`func (o *StaticSite) GetNamesOk() (*[]string, bool)`

GetNamesOk returns a tuple with the Names field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNames

`func (o *StaticSite) SetNames(v []string)`

SetNames sets Names field to given value.


### GetState

`func (o *StaticSite) GetState() string`

GetState returns the State field if non-nil, zero value otherwise.

### GetStateOk

`func (o *StaticSite) GetStateOk() (*string, bool)`

GetStateOk returns a tuple with the State field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetState

`func (o *StaticSite) SetState(v string)`

SetState sets State field to given value.


### GetSpa

`func (o *StaticSite) GetSpa() string`

GetSpa returns the Spa field if non-nil, zero value otherwise.

### GetSpaOk

`func (o *StaticSite) GetSpaOk() (*string, bool)`

GetSpaOk returns a tuple with the Spa field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSpa

`func (o *StaticSite) SetSpa(v string)`

SetSpa sets Spa field to given value.


### GetSpaFromFile

`func (o *StaticSite) GetSpaFromFile() bool`

GetSpaFromFile returns the SpaFromFile field if non-nil, zero value otherwise.

### GetSpaFromFileOk

`func (o *StaticSite) GetSpaFromFileOk() (*bool, bool)`

GetSpaFromFileOk returns a tuple with the SpaFromFile field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSpaFromFile

`func (o *StaticSite) SetSpaFromFile(v bool)`

SetSpaFromFile sets SpaFromFile field to given value.


### GetCanonical

`func (o *StaticSite) GetCanonical() string`

GetCanonical returns the Canonical field if non-nil, zero value otherwise.

### GetCanonicalOk

`func (o *StaticSite) GetCanonicalOk() (*string, bool)`

GetCanonicalOk returns a tuple with the Canonical field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCanonical

`func (o *StaticSite) SetCanonical(v string)`

SetCanonical sets Canonical field to given value.


### SetCanonicalNil

`func (o *StaticSite) SetCanonicalNil(b bool)`

 SetCanonicalNil sets the value for Canonical to be an explicit nil

### UnsetCanonical
`func (o *StaticSite) UnsetCanonical()`

UnsetCanonical ensures that no value is present for Canonical, not even an explicit nil
### GetLiveRelease

`func (o *StaticSite) GetLiveRelease() string`

GetLiveRelease returns the LiveRelease field if non-nil, zero value otherwise.

### GetLiveReleaseOk

`func (o *StaticSite) GetLiveReleaseOk() (*string, bool)`

GetLiveReleaseOk returns a tuple with the LiveRelease field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLiveRelease

`func (o *StaticSite) SetLiveRelease(v string)`

SetLiveRelease sets LiveRelease field to given value.


### SetLiveReleaseNil

`func (o *StaticSite) SetLiveReleaseNil(b bool)`

 SetLiveReleaseNil sets the value for LiveRelease to be an explicit nil

### UnsetLiveRelease
`func (o *StaticSite) UnsetLiveRelease()`

UnsetLiveRelease ensures that no value is present for LiveRelease, not even an explicit nil
### GetCertificateExpiresAt

`func (o *StaticSite) GetCertificateExpiresAt() string`

GetCertificateExpiresAt returns the CertificateExpiresAt field if non-nil, zero value otherwise.

### GetCertificateExpiresAtOk

`func (o *StaticSite) GetCertificateExpiresAtOk() (*string, bool)`

GetCertificateExpiresAtOk returns a tuple with the CertificateExpiresAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCertificateExpiresAt

`func (o *StaticSite) SetCertificateExpiresAt(v string)`

SetCertificateExpiresAt sets CertificateExpiresAt field to given value.


### SetCertificateExpiresAtNil

`func (o *StaticSite) SetCertificateExpiresAtNil(b bool)`

 SetCertificateExpiresAtNil sets the value for CertificateExpiresAt to be an explicit nil

### UnsetCertificateExpiresAt
`func (o *StaticSite) UnsetCertificateExpiresAt()`

UnsetCertificateExpiresAt ensures that no value is present for CertificateExpiresAt, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


