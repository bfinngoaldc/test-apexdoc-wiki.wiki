

**Author** Kumar Balan


**Group** API - Bridg - Flags

## Constructors
### `public VCC_FlagService()`

empty default constructor

---
## Fields

### `public TYPE_FLAG` → `String`


### `public VCC_FLAG_NAMEDCRED` → `String`


### `public enviornment` → `String`


---
## Methods
### `public VCC_FlagResponseWrp getFlags(VCC_FlagLightningRequestWrp flagReqWrp)`

Get Flags

#### Parameters

|Param|Description|
|---|---|
|`flagReqWrp`|VCC_FlagLightningRequestWrp|

#### Returns

|Type|Description|
|---|---|
|`VCC_FlagResponseWrp`|VCC_FlagResponseWrp|

### `public HttpResponse retrieveFlagCallout(String recordId, String facility, String startDate, String endDate)`
#### Parameters

|Param|Description|
|---|---|
|`recordId`||
|`facility`||
|`startDate`||
|`endDate`||

#### Returns

|Type|Description|
|---|---|
|`HttpResponse`|HttpResponse|

### `public HttpResponse retrieveWomenHealthCallout(String recordId, String facility, String startDate, String endDate)`

This method retrieves Women Health Callout.

#### Parameters

|Param|Description|
|---|---|
|`recordId`|Input recordId that represents the unique identifier of the record.|
|`facility`|Input facility, as a string, that specifies the facility to be used.|
|`startDate`|Start date for the request in string format.|
|`endDate`|End date for the request in string format.|

#### Returns

|Type|Description|
|---|---|
|`HttpResponse`|HttpResponse The method returns the Http Response after making the request.|

#### Example
```apex
HttpResponse response = retrieveWomenHealthCallout('recordId123', 'facilityX', '2022-01-01', '2022-12-31');
```


---
