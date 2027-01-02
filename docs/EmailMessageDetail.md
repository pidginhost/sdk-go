# EmailMessageDetail

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**MessageId** | **string** |  | 
**Recipient** | **string** |  | 
**Status** | [**EmailMessageStatusEnum**](EmailMessageStatusEnum.md) |  | 
**Reason** | **string** | Why the message is delayed or was not delivered. Empty otherwise. | 
**LastEventAt** | **string** |  | 
**Events** | [**[]EmailMessageEvent**](EmailMessageEvent.md) |  | 

## Methods

### NewEmailMessageDetail

`func NewEmailMessageDetail(messageId string, recipient string, status EmailMessageStatusEnum, reason string, lastEventAt string, events []EmailMessageEvent, ) *EmailMessageDetail`

NewEmailMessageDetail instantiates a new EmailMessageDetail object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewEmailMessageDetailWithDefaults

`func NewEmailMessageDetailWithDefaults() *EmailMessageDetail`

NewEmailMessageDetailWithDefaults instantiates a new EmailMessageDetail object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMessageId

`func (o *EmailMessageDetail) GetMessageId() string`

GetMessageId returns the MessageId field if non-nil, zero value otherwise.

### GetMessageIdOk

`func (o *EmailMessageDetail) GetMessageIdOk() (*string, bool)`

GetMessageIdOk returns a tuple with the MessageId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessageId

`func (o *EmailMessageDetail) SetMessageId(v string)`

SetMessageId sets MessageId field to given value.


### GetRecipient

`func (o *EmailMessageDetail) GetRecipient() string`

GetRecipient returns the Recipient field if non-nil, zero value otherwise.

### GetRecipientOk

`func (o *EmailMessageDetail) GetRecipientOk() (*string, bool)`

GetRecipientOk returns a tuple with the Recipient field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecipient

`func (o *EmailMessageDetail) SetRecipient(v string)`

SetRecipient sets Recipient field to given value.


### GetStatus

`func (o *EmailMessageDetail) GetStatus() EmailMessageStatusEnum`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *EmailMessageDetail) GetStatusOk() (*EmailMessageStatusEnum, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *EmailMessageDetail) SetStatus(v EmailMessageStatusEnum)`

SetStatus sets Status field to given value.


### GetReason

`func (o *EmailMessageDetail) GetReason() string`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *EmailMessageDetail) GetReasonOk() (*string, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *EmailMessageDetail) SetReason(v string)`

SetReason sets Reason field to given value.


### GetLastEventAt

`func (o *EmailMessageDetail) GetLastEventAt() string`

GetLastEventAt returns the LastEventAt field if non-nil, zero value otherwise.

### GetLastEventAtOk

`func (o *EmailMessageDetail) GetLastEventAtOk() (*string, bool)`

GetLastEventAtOk returns a tuple with the LastEventAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastEventAt

`func (o *EmailMessageDetail) SetLastEventAt(v string)`

SetLastEventAt sets LastEventAt field to given value.


### GetEvents

`func (o *EmailMessageDetail) GetEvents() []EmailMessageEvent`

GetEvents returns the Events field if non-nil, zero value otherwise.

### GetEventsOk

`func (o *EmailMessageDetail) GetEventsOk() (*[]EmailMessageEvent, bool)`

GetEventsOk returns a tuple with the Events field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEvents

`func (o *EmailMessageDetail) SetEvents(v []EmailMessageEvent)`

SetEvents sets Events field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


