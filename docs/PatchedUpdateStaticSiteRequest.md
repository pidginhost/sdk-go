# PatchedUpdateStaticSiteRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Spa** | Pointer to [**SpaEnum**](SpaEnum.md) |  | [optional] 
**Canonical** | Pointer to **NullableString** |  | [optional] 

## Methods

### NewPatchedUpdateStaticSiteRequest

`func NewPatchedUpdateStaticSiteRequest() *PatchedUpdateStaticSiteRequest`

NewPatchedUpdateStaticSiteRequest instantiates a new PatchedUpdateStaticSiteRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPatchedUpdateStaticSiteRequestWithDefaults

`func NewPatchedUpdateStaticSiteRequestWithDefaults() *PatchedUpdateStaticSiteRequest`

NewPatchedUpdateStaticSiteRequestWithDefaults instantiates a new PatchedUpdateStaticSiteRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSpa

`func (o *PatchedUpdateStaticSiteRequest) GetSpa() SpaEnum`

GetSpa returns the Spa field if non-nil, zero value otherwise.

### GetSpaOk

`func (o *PatchedUpdateStaticSiteRequest) GetSpaOk() (*SpaEnum, bool)`

GetSpaOk returns a tuple with the Spa field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSpa

`func (o *PatchedUpdateStaticSiteRequest) SetSpa(v SpaEnum)`

SetSpa sets Spa field to given value.

### HasSpa

`func (o *PatchedUpdateStaticSiteRequest) HasSpa() bool`

HasSpa returns a boolean if a field has been set.

### GetCanonical

`func (o *PatchedUpdateStaticSiteRequest) GetCanonical() string`

GetCanonical returns the Canonical field if non-nil, zero value otherwise.

### GetCanonicalOk

`func (o *PatchedUpdateStaticSiteRequest) GetCanonicalOk() (*string, bool)`

GetCanonicalOk returns a tuple with the Canonical field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCanonical

`func (o *PatchedUpdateStaticSiteRequest) SetCanonical(v string)`

SetCanonical sets Canonical field to given value.

### HasCanonical

`func (o *PatchedUpdateStaticSiteRequest) HasCanonical() bool`

HasCanonical returns a boolean if a field has been set.

### SetCanonicalNil

`func (o *PatchedUpdateStaticSiteRequest) SetCanonicalNil(b bool)`

 SetCanonicalNil sets the value for Canonical to be an explicit nil

### UnsetCanonical
`func (o *PatchedUpdateStaticSiteRequest) UnsetCanonical()`

UnsetCanonical ensures that no value is present for Canonical, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


