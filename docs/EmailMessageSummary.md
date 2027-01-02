# EmailMessageSummary

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**MessageId** | **string** |  | 
**Recipient** | **string** |  | 
**Status** | [**EmailMessageStatusEnum**](EmailMessageStatusEnum.md) |  | 
**Reason** | **string** | Why the message is delayed or was not delivered. Empty otherwise. | 
**LastEventAt** | **string** |  | 

## Methods

### NewEmailMessageSummary

`func NewEmailMessageSummary(messageId string, recipient string, status EmailMessageStatusEnum, reason string, lastEventAt string, ) *EmailMessageSummary`

NewEmailMessageSummary instantiates a new EmailMessageSummary object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewEmailMessageSummaryWithDefaults

`func NewEmailMessageSummaryWithDefaults() *EmailMessageSummary`

NewEmailMessageSummaryWithDefaults instantiates a new EmailMessageSummary object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMessageId

`func (o *EmailMessageSummary) GetMessageId() string`

GetMessageId returns the MessageId field if non-nil, zero value otherwise.

### GetMessageIdOk

`func (o *EmailMessageSummary) GetMessageIdOk() (*string, bool)`

GetMessageIdOk returns a tuple with the MessageId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessageId

`func (o *EmailMessageSummary) SetMessageId(v string)`

SetMessageId sets MessageId field to given value.


### GetRecipient

`func (o *EmailMessageSummary) GetRecipient() string`

GetRecipient returns the Recipient field if non-nil, zero value otherwise.

### GetRecipientOk

`func (o *EmailMessageSummary) GetRecipientOk() (*string, bool)`

GetRecipientOk returns a tuple with the Recipient field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecipient

`func (o *EmailMessageSummary) SetRecipient(v string)`

SetRecipient sets Recipient field to given value.


### GetStatus

`func (o *EmailMessageSummary) GetStatus() EmailMessageStatusEnum`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *EmailMessageSummary) GetStatusOk() (*EmailMessageStatusEnum, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *EmailMessageSummary) SetStatus(v EmailMessageStatusEnum)`

SetStatus sets Status field to given value.


### GetReason

`func (o *EmailMessageSummary) GetReason() string`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *EmailMessageSummary) GetReasonOk() (*string, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *EmailMessageSummary) SetReason(v string)`

SetReason sets Reason field to given value.


### GetLastEventAt

`func (o *EmailMessageSummary) GetLastEventAt() string`

GetLastEventAt returns the LastEventAt field if non-nil, zero value otherwise.

### GetLastEventAtOk

`func (o *EmailMessageSummary) GetLastEventAtOk() (*string, bool)`

GetLastEventAtOk returns a tuple with the LastEventAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastEventAt

`func (o *EmailMessageSummary) SetLastEventAt(v string)`

SetLastEventAt sets LastEventAt field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


