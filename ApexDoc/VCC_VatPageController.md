
Controller for VAT Page
VAT - VistA Access Test


**Author** Patrick Skamarak

## Fields

### `private NO_TEST_CONFIG_TEMPLATE` → `String`


---
## Methods
### `public static RunTestForSiteResult runTestForSite(Map<String,Object> parametersObject)`

`AURAENABLED`

Run Test for Site starts vdif test run given params map

#### Parameters

|Param|Description|
|---|---|
|`parametersObject`||

#### Returns

|Type|Description|
|---|---|
|`RunTestForSiteResult`|`RunTestForSiteResult`|

### `public static RunTestForSiteResult runTestForSite(RunTestForSiteParameters parameters)`
### `public static Id getRecordTypeId()`

`AURAENABLED`

gets the record tyoe id from test configuration on test patient

#### Returns

|Type|Description|
|---|---|
|`Id`|`Id`|

### `public static String getToken()`

`AURAENABLED`
### `public static List<IAM_SSOi_Vista_Instance_to_User_DUZ__c> getUserSites()`

`AURAENABLED`

gets the user sites from provider instance settings based on running user info

#### Returns

|Type|Description|
|---|---|
|`List<IAM_SSOi_Vista_Instance_to_User_DUZ__c>`|`List<IAM_SSOi_Vista_Instance_to_User_DUZ__c>`|

---
## Classes
### RunTestForSiteParameters

`TESTVISIBLE`

Run Test For Site Parameters object definition

#### Constructors
##### `public RunTestForSiteParameters(Map&lt;String,Object&gt; params)`

constructor with param map as argument

###### Parameters

|Param|Description|
|---|---|
|`params`||

---
#### Fields

##### `public testConfigDataSelector` → `VCC_TestConfigurationDataSelector`


##### `public testRunDomain` → `VCC_TestRunDomain`


##### `public vdifParametersDomain` → `VCC_VdifParametersDomain`


---
#### Properties

##### `public duz` → `String`


getter/setter

##### `public esig` → `String`


getter/setter

##### `public serviceApiName` → `String`


getter/setter

##### `public siteCode` → `String`


getter/setter

##### `public token` → `String`


getter/setter

---

### RunTestForSiteResult

Run Test For Site Result Object definition

#### Constructors
##### `public RunTestForSiteResult(String siteCode, Boolean success, String failReason)`

constructor with arguments

###### Parameters

|Param|Description|
|---|---|
|`siteCode`||
|`success`||
|`failReason`||

---
#### Fields

##### `public failReason` → `String`

`AURAENABLED` 

##### `public siteCode` → `String`

`AURAENABLED` 

##### `public success` → `Boolean`

`AURAENABLED` 

---

---
