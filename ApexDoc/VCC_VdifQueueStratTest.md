
**Implemented types**

[VCC_VdifQueueableCallback.Strategy](VCC_VdifQueueableCallback.Strategy)

## Fields

### `public onCalloutResponseCalled` → `Boolean`


### `public onExceptionCalled` → `Boolean`


### `public onQueueableEndCalled` → `Boolean`


### `public onQueueableStartCalled` → `Boolean`


### `public throwMockException` → `Boolean`


---
## Methods
### `public void onQueueableStart(VCC_VdifQueueableCallback vdifQueueableCallback)`
### `public void onException(Exception e, VCC_VdifQueueableCallback vdifQueueableCallback)`

This method is used to mock calls to onException

#### Parameters

|Param|Description|
|---|---|
|`e`||
|`vdifQueueableCallback`||

### `public void onCalloutResponse(Object response, VCC_VdifQueueableCallback vdifQueueableCallback)`

This method is used to mock calls to onCalloutResponse

#### Parameters

|Param|Description|
|---|---|
|`response`||
|`vdifQueueableCallback`||

### `public void onQueueableEnd(VCC_VdifQueueableCallback vdifQueueableCallback)`

This method is used to mock calls to onQueueableEnd

#### Parameters

|Param|Description|
|---|---|
|`vdifQueueableCallback`||

---
## Classes
### MockException

Custom exception class


**Inheritance**

MockException


---
