
[Callable](Callable)

## Constructors
### `public VCC_VdifQueueableCallback(VCC_VdifParameters vdifParameters, Strategy strategy)`
### `private VCC_VdifQueueableCallback()`

`TESTVISIBLE`
---
## Properties

### `public previousStage` → `Stage`


### `public stage` → `Stage`


### `public strategy` → `Strategy`


### `public vdifParameters` → `VCC_VdifParameters`


---
## Methods
### `private void setStage(Stage stage)`

`TESTVISIBLE`
### `private void setPreviousStage(Stage stage)`

`TESTVISIBLE`
### `public Stage getStage()`
### `public Stage getPreviousStage()`
### `public VCC_VdifParameters getVdifParameters()`
### `public Strategy getStrategy()`
### `public Id enqueueStage(Stage vdifStage)`
### `public Object call(String action, Map<String,Object> args)`
### `private Object handleCall(String action, Map<String,Object> args)`
---
## Enums
### Stage

---
## Interfaces
### Strategy
#### Methods
##### `public void onQueueableStart(VCC_VdifQueueableCallback vdifQueueableCallback)`
##### `public void onException(Exception e, VCC_VdifQueueableCallback vdifQueueableCallback)`
##### `public void onCalloutResponse(Object response, VCC_VdifQueueableCallback vdifQueueableCallback)`
##### `public void onQueueableEnd(VCC_VdifQueueableCallback vdifQueueableCallback)`
---

