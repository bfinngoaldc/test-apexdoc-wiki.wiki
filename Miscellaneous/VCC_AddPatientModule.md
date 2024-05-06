

**Author** Patrick Skamarak

## Constructors
### `public VCC_AddPatientModule()`
### `public VCC_AddPatientModule(VCC_AccountSelector accountSelector, VCC_MpiPackageConnector mpiPackageConnector)`

`SUPPRESSWARNINGS`
---
## Properties

### `public accountSelector` → `VCC_AccountSelector`


### `public mpiPackageConnector` → `VCC_MpiPackageConnector`


---
## Methods
### `public AddVeteranResult addVeteran(Map<String,Object> mpiSearchResult, SavePoint savepoint)`

Service method.

#### Parameters

|Param|Description|
|---|---|
|`mpiSearchResult`|the mpiSearchResult|
|`resultTemplate`|the result template that handles the result|

### `public SearchCrmResult searchCrm(Map<String,Object> params)`
### `public MPIDynamicPersonSearchController searchMpi(Map<String,Object> params)`
---
## Classes
### AddVeteranResult
#### Constructors
##### `public AddVeteranResult(Account account, Boolean isExistingAccount)`
##### `private AddVeteranResult()`

`TESTVISIBLE`
---
#### Properties

##### `public accountId` → `Id`


##### `public patientExists` → `Boolean`


---

### ModuleException

**Inheritance**

ModuleException


### SearchCrmResult
#### Constructors
##### `public SearchCrmResult(List&lt;Account&gt; accountList)`
##### `private SearchCrmResult()`

`TESTVISIBLE`
---
#### Properties

##### `public accountList` → `List&lt;Account&gt;`


---

---
