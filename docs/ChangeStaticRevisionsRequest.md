# ChangeStaticRevisionsRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Enabled** | **bool** |  | 
**DeleteVersions** | Pointer to **bool** | Required to turn off: all earlier versions are deleted. | [optional] [default to false]

## Methods

### NewChangeStaticRevisionsRequest

`func NewChangeStaticRevisionsRequest(enabled bool, ) *ChangeStaticRevisionsRequest`

NewChangeStaticRevisionsRequest instantiates a new ChangeStaticRevisionsRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewChangeStaticRevisionsRequestWithDefaults

`func NewChangeStaticRevisionsRequestWithDefaults() *ChangeStaticRevisionsRequest`

NewChangeStaticRevisionsRequestWithDefaults instantiates a new ChangeStaticRevisionsRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEnabled

`func (o *ChangeStaticRevisionsRequest) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *ChangeStaticRevisionsRequest) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *ChangeStaticRevisionsRequest) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.


### GetDeleteVersions

`func (o *ChangeStaticRevisionsRequest) GetDeleteVersions() bool`

GetDeleteVersions returns the DeleteVersions field if non-nil, zero value otherwise.

### GetDeleteVersionsOk

`func (o *ChangeStaticRevisionsRequest) GetDeleteVersionsOk() (*bool, bool)`

GetDeleteVersionsOk returns a tuple with the DeleteVersions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeleteVersions

`func (o *ChangeStaticRevisionsRequest) SetDeleteVersions(v bool)`

SetDeleteVersions sets DeleteVersions field to given value.

### HasDeleteVersions

`func (o *ChangeStaticRevisionsRequest) HasDeleteVersions() bool`

HasDeleteVersions returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


