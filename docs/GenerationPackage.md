# GenerationPackage

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int32** |  | 
**Slug** | **string** |  | 
**Name** | **string** |  | 
**Cpu** | **NullableInt32** |  | 
**Ram** | **NullableInt32** | Memory, in GB. | 
**DiskSize** | **NullableInt32** | Disk size, in GB. | 
**Traffic** | **NullableInt32** | Included monthly traffic, in TB. | 
**Price** | **string** |  | 
**PricePerHour** | **string** |  | 

## Methods

### NewGenerationPackage

`func NewGenerationPackage(id int32, slug string, name string, cpu NullableInt32, ram NullableInt32, diskSize NullableInt32, traffic NullableInt32, price string, pricePerHour string, ) *GenerationPackage`

NewGenerationPackage instantiates a new GenerationPackage object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGenerationPackageWithDefaults

`func NewGenerationPackageWithDefaults() *GenerationPackage`

NewGenerationPackageWithDefaults instantiates a new GenerationPackage object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *GenerationPackage) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *GenerationPackage) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *GenerationPackage) SetId(v int32)`

SetId sets Id field to given value.


### GetSlug

`func (o *GenerationPackage) GetSlug() string`

GetSlug returns the Slug field if non-nil, zero value otherwise.

### GetSlugOk

`func (o *GenerationPackage) GetSlugOk() (*string, bool)`

GetSlugOk returns a tuple with the Slug field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSlug

`func (o *GenerationPackage) SetSlug(v string)`

SetSlug sets Slug field to given value.


### GetName

`func (o *GenerationPackage) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *GenerationPackage) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *GenerationPackage) SetName(v string)`

SetName sets Name field to given value.


### GetCpu

`func (o *GenerationPackage) GetCpu() int32`

GetCpu returns the Cpu field if non-nil, zero value otherwise.

### GetCpuOk

`func (o *GenerationPackage) GetCpuOk() (*int32, bool)`

GetCpuOk returns a tuple with the Cpu field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCpu

`func (o *GenerationPackage) SetCpu(v int32)`

SetCpu sets Cpu field to given value.


### SetCpuNil

`func (o *GenerationPackage) SetCpuNil(b bool)`

 SetCpuNil sets the value for Cpu to be an explicit nil

### UnsetCpu
`func (o *GenerationPackage) UnsetCpu()`

UnsetCpu ensures that no value is present for Cpu, not even an explicit nil
### GetRam

`func (o *GenerationPackage) GetRam() int32`

GetRam returns the Ram field if non-nil, zero value otherwise.

### GetRamOk

`func (o *GenerationPackage) GetRamOk() (*int32, bool)`

GetRamOk returns a tuple with the Ram field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRam

`func (o *GenerationPackage) SetRam(v int32)`

SetRam sets Ram field to given value.


### SetRamNil

`func (o *GenerationPackage) SetRamNil(b bool)`

 SetRamNil sets the value for Ram to be an explicit nil

### UnsetRam
`func (o *GenerationPackage) UnsetRam()`

UnsetRam ensures that no value is present for Ram, not even an explicit nil
### GetDiskSize

`func (o *GenerationPackage) GetDiskSize() int32`

GetDiskSize returns the DiskSize field if non-nil, zero value otherwise.

### GetDiskSizeOk

`func (o *GenerationPackage) GetDiskSizeOk() (*int32, bool)`

GetDiskSizeOk returns a tuple with the DiskSize field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDiskSize

`func (o *GenerationPackage) SetDiskSize(v int32)`

SetDiskSize sets DiskSize field to given value.


### SetDiskSizeNil

`func (o *GenerationPackage) SetDiskSizeNil(b bool)`

 SetDiskSizeNil sets the value for DiskSize to be an explicit nil

### UnsetDiskSize
`func (o *GenerationPackage) UnsetDiskSize()`

UnsetDiskSize ensures that no value is present for DiskSize, not even an explicit nil
### GetTraffic

`func (o *GenerationPackage) GetTraffic() int32`

GetTraffic returns the Traffic field if non-nil, zero value otherwise.

### GetTrafficOk

`func (o *GenerationPackage) GetTrafficOk() (*int32, bool)`

GetTrafficOk returns a tuple with the Traffic field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTraffic

`func (o *GenerationPackage) SetTraffic(v int32)`

SetTraffic sets Traffic field to given value.


### SetTrafficNil

`func (o *GenerationPackage) SetTrafficNil(b bool)`

 SetTrafficNil sets the value for Traffic to be an explicit nil

### UnsetTraffic
`func (o *GenerationPackage) UnsetTraffic()`

UnsetTraffic ensures that no value is present for Traffic, not even an explicit nil
### GetPrice

`func (o *GenerationPackage) GetPrice() string`

GetPrice returns the Price field if non-nil, zero value otherwise.

### GetPriceOk

`func (o *GenerationPackage) GetPriceOk() (*string, bool)`

GetPriceOk returns a tuple with the Price field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrice

`func (o *GenerationPackage) SetPrice(v string)`

SetPrice sets Price field to given value.


### GetPricePerHour

`func (o *GenerationPackage) GetPricePerHour() string`

GetPricePerHour returns the PricePerHour field if non-nil, zero value otherwise.

### GetPricePerHourOk

`func (o *GenerationPackage) GetPricePerHourOk() (*string, bool)`

GetPricePerHourOk returns a tuple with the PricePerHour field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPricePerHour

`func (o *GenerationPackage) SetPricePerHour(v string)`

SetPricePerHour sets PricePerHour field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


