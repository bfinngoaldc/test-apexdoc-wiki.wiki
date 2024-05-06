
Modifies provider inforomation of a given vdifParameters object. Also provides test/dummy data


**Author** Liberty


**Since** 01/09/2024


**Group** VAHC

## Methods
### `public void addDataFromTestConfig(VCC_VdifParameters vdifParameters, VCC_Test_Configuration_Data__C testConfigurationData)`

For testing, populates a vdifParameter object with test data for vdifNote and vdifPatient sections

#### Parameters

|Param|Description|
|---|---|
|`vdifParameters`||
|`testConfigurationData`||

### `private void populateVdifNote(VCC_VdifNote vdifNote, VCC_Test_Configuration_Data__C testConfigurationData)`

`TESTVISIBLE`
### `private void populateVdifPatient(VCC_VdifPatient vdfiPatient, VCC_Test_Configuration_Data__C testConfigurationData)`

`TESTVISIBLE`
### `public void populateProviderInfo(VCC_VdifParameters vdifParameters, String esig, String siteCode, String duz, String token)`

Populates the provided vdifParameters object with provider based on arguments passed in. also assigns the esig, site code, and token

#### Parameters

|Param|Description|
|---|---|
|`vdifParameters`||
|`esig`||
|`siteCode`||
|`duz`||
|`token`||

### `private void fillParametersWithDummyData(VCC_VdifParameters vdifParameters)`

`TESTVISIBLE`
---
