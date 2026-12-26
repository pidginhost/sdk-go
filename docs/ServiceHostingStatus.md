# ServiceHostingStatus

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**State** | **string** |  | 
**Reason** | **NullableString** |  | 
**CheckedAt** | **NullableString** |  | 

## Methods

### NewServiceHostingStatus

`func NewServiceHostingStatus(state string, reason NullableString, checkedAt NullableString, ) *ServiceHostingStatus`

NewServiceHostingStatus instantiates a new ServiceHostingStatus object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewServiceHostingStatusWithDefaults

`func NewServiceHostingStatusWithDefaults() *ServiceHostingStatus`

NewServiceHostingStatusWithDefaults instantiates a new ServiceHostingStatus object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetState

`func (o *ServiceHostingStatus) GetState() string`

GetState returns the State field if non-nil, zero value otherwise.

### GetStateOk

`func (o *ServiceHostingStatus) GetStateOk() (*string, bool)`

GetStateOk returns a tuple with the State field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetState

`func (o *ServiceHostingStatus) SetState(v string)`

SetState sets State field to given value.


### GetReason

`func (o *ServiceHostingStatus) GetReason() string`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *ServiceHostingStatus) GetReasonOk() (*string, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *ServiceHostingStatus) SetReason(v string)`

SetReason sets Reason field to given value.


### SetReasonNil

`func (o *ServiceHostingStatus) SetReasonNil(b bool)`

 SetReasonNil sets the value for Reason to be an explicit nil

### UnsetReason
`func (o *ServiceHostingStatus) UnsetReason()`

UnsetReason ensures that no value is present for Reason, not even an explicit nil
### GetCheckedAt

`func (o *ServiceHostingStatus) GetCheckedAt() string`

GetCheckedAt returns the CheckedAt field if non-nil, zero value otherwise.

### GetCheckedAtOk

`func (o *ServiceHostingStatus) GetCheckedAtOk() (*string, bool)`

GetCheckedAtOk returns a tuple with the CheckedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCheckedAt

`func (o *ServiceHostingStatus) SetCheckedAt(v string)`

SetCheckedAt sets CheckedAt field to given value.


### SetCheckedAtNil

`func (o *ServiceHostingStatus) SetCheckedAtNil(b bool)`

 SetCheckedAtNil sets the value for CheckedAt to be an explicit nil

### UnsetCheckedAt
`func (o *ServiceHostingStatus) UnsetCheckedAt()`

UnsetCheckedAt ensures that no value is present for CheckedAt, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


