---
## Fields

### `public INVALID_CONFIG` → `String`


### `private privateInstance` → `VCC_TestRunService`

`TESTVISIBLE` 

---
## Properties

### `public instance` → `VCC_TestRunService`


---
## Methods
### `private static VCC_Stub stub()`

`TESTVISIBLE`
### `public VCC_Test_Run__c insertTestRun(VCC_Test_Run__c testRun)`
### `public List<VCC_Test_Run__c> insertTestRuns(List<VCC_Test_Run__c> testRunList)`
### `public void updateTestRun(VCC_Test_Run__c testRun)`
### `public void updateTestRuns(List<VCC_Test_Run__c> testRunList)`
### `public VCC_Test_Run_Callout__c addCalloutData(VCC_Test_Run__c testRun, VCC_HttpIntercept_Observer httpData)`
### `public void raiseInvalidConfigurationException(Id recordId, String invalidReason)`
### `public void validateVdifTestConfiguration(VCC_Test_Configuration_Data__c testConfig)`
---
## Classes
### InvalidConfigurationException

**Inheritance**

InvalidConfigurationException


---
