# SentMessage

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Address** | **string** |  | 
**MessageId** | **string** | Id of the message to this recipient in the message history. | 
**Status** | [**SentMessageStatusEnum**](SentMessageStatusEnum.md) | An unknown message may have been sent. Check the history before you send it again.  * &#x60;queued&#x60; - queued * &#x60;failed&#x60; - failed * &#x60;unknown&#x60; - unknown | 

## Methods

### NewSentMessage

`func NewSentMessage(address string, messageId string, status SentMessageStatusEnum, ) *SentMessage`

NewSentMessage instantiates a new SentMessage object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSentMessageWithDefaults

`func NewSentMessageWithDefaults() *SentMessage`

NewSentMessageWithDefaults instantiates a new SentMessage object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAddress

`func (o *SentMessage) GetAddress() string`

GetAddress returns the Address field if non-nil, zero value otherwise.

### GetAddressOk

`func (o *SentMessage) GetAddressOk() (*string, bool)`

GetAddressOk returns a tuple with the Address field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAddress

`func (o *SentMessage) SetAddress(v string)`

SetAddress sets Address field to given value.


### GetMessageId

`func (o *SentMessage) GetMessageId() string`

GetMessageId returns the MessageId field if non-nil, zero value otherwise.

### GetMessageIdOk

`func (o *SentMessage) GetMessageIdOk() (*string, bool)`

GetMessageIdOk returns a tuple with the MessageId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessageId

`func (o *SentMessage) SetMessageId(v string)`

SetMessageId sets MessageId field to given value.


### GetStatus

`func (o *SentMessage) GetStatus() SentMessageStatusEnum`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *SentMessage) GetStatusOk() (*SentMessageStatusEnum, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *SentMessage) SetStatus(v SentMessageStatusEnum)`

SetStatus sets Status field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


