# EmailMessageEvent

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Status** | [**EmailMessageStatusEnum**](EmailMessageStatusEnum.md) |  | 
**Time** | **string** |  | 
**BounceType** | **string** |  | [readonly] 
**Classification** | **string** |  | [readonly] 
**ResponseCode** | **NullableInt32** |  | [readonly] 
**ResponseText** | **string** |  | [readonly] 

## Methods

### NewEmailMessageEvent

`func NewEmailMessageEvent(status EmailMessageStatusEnum, time string, bounceType string, classification string, responseCode NullableInt32, responseText string, ) *EmailMessageEvent`

NewEmailMessageEvent instantiates a new EmailMessageEvent object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewEmailMessageEventWithDefaults

`func NewEmailMessageEventWithDefaults() *EmailMessageEvent`

NewEmailMessageEventWithDefaults instantiates a new EmailMessageEvent object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetStatus

`func (o *EmailMessageEvent) GetStatus() EmailMessageStatusEnum`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *EmailMessageEvent) GetStatusOk() (*EmailMessageStatusEnum, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *EmailMessageEvent) SetStatus(v EmailMessageStatusEnum)`

SetStatus sets Status field to given value.


### GetTime

`func (o *EmailMessageEvent) GetTime() string`

GetTime returns the Time field if non-nil, zero value otherwise.

### GetTimeOk

`func (o *EmailMessageEvent) GetTimeOk() (*string, bool)`

GetTimeOk returns a tuple with the Time field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTime

`func (o *EmailMessageEvent) SetTime(v string)`

SetTime sets Time field to given value.


### GetBounceType

`func (o *EmailMessageEvent) GetBounceType() string`

GetBounceType returns the BounceType field if non-nil, zero value otherwise.

### GetBounceTypeOk

`func (o *EmailMessageEvent) GetBounceTypeOk() (*string, bool)`

GetBounceTypeOk returns a tuple with the BounceType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBounceType

`func (o *EmailMessageEvent) SetBounceType(v string)`

SetBounceType sets BounceType field to given value.


### GetClassification

`func (o *EmailMessageEvent) GetClassification() string`

GetClassification returns the Classification field if non-nil, zero value otherwise.

### GetClassificationOk

`func (o *EmailMessageEvent) GetClassificationOk() (*string, bool)`

GetClassificationOk returns a tuple with the Classification field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClassification

`func (o *EmailMessageEvent) SetClassification(v string)`

SetClassification sets Classification field to given value.


### GetResponseCode

`func (o *EmailMessageEvent) GetResponseCode() int32`

GetResponseCode returns the ResponseCode field if non-nil, zero value otherwise.

### GetResponseCodeOk

`func (o *EmailMessageEvent) GetResponseCodeOk() (*int32, bool)`

GetResponseCodeOk returns a tuple with the ResponseCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResponseCode

`func (o *EmailMessageEvent) SetResponseCode(v int32)`

SetResponseCode sets ResponseCode field to given value.


### SetResponseCodeNil

`func (o *EmailMessageEvent) SetResponseCodeNil(b bool)`

 SetResponseCodeNil sets the value for ResponseCode to be an explicit nil

### UnsetResponseCode
`func (o *EmailMessageEvent) UnsetResponseCode()`

UnsetResponseCode ensures that no value is present for ResponseCode, not even an explicit nil
### GetResponseText

`func (o *EmailMessageEvent) GetResponseText() string`

GetResponseText returns the ResponseText field if non-nil, zero value otherwise.

### GetResponseTextOk

`func (o *EmailMessageEvent) GetResponseTextOk() (*string, bool)`

GetResponseTextOk returns a tuple with the ResponseText field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResponseText

`func (o *EmailMessageEvent) SetResponseText(v string)`

SetResponseText sets ResponseText field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


