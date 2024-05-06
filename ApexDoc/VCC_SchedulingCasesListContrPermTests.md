
`ISTEST`

Name: VCC_SchedulingCasesListContrPermTests


**Author** Brenda Finn


**Date** 1/20/2024


**Group** Depeche Code


**See** [VCC_SchedulingCasesListController for class being tested](VCC_SchedulingCasesListController for class being tested)


**See** [VCC_SchedulingCasesListContrUnitTest for unit tests](VCC_SchedulingCasesListContrUnitTest for unit tests)


**See** [VCC_SchedulingCasesListControllerTest for functional tests Suppressing PMD rule enforcing use of System.runAs() to avoid false positives caused by System.runAs() being invoked in helperMethod 'getCaseListAsUser()'. Each test method calls a private test util function called 'getCaseListAsUser(userToRunAs)' which wraps the tested method  in Test.StartTest/StopTest and System.RunAs(). This allows us to not repeat this boilerplate in every unit test,  and potentially reuse it for different personas.](VCC_SchedulingCasesListControllerTest for functional tests Suppressing PMD rule enforcing use of System.runAs() to avoid false positives caused by System.runAs() being invoked in helperMethod 'getCaseListAsUser()'. Each test method calls a private test util function called 'getCaseListAsUser(userToRunAs)' which wraps the tested method  in Test.StartTest/StopTest and System.RunAs(). This allows us to not repeat this boilerplate in every unit test,  and potentially reuse it for different personas.)

## Fields

### `private SYS_ADMIN_USER` → `User`


### `private VAHC_ADMIN_PERM_SET_ID` → `Id`


### `private VAVET_BASE_USER` → `User`


---
## Methods
### `private static void permSysAdminSchedulingCaseListPositive()`

`ISTEST`

Test scenario where there is data to return and user (Sys Admin) has correct permissions

### `private static void permVAVetsSchedulingCaseListNegative()`

`ISTEST`

Test scenario where there is data to return and user (VA Vets) does not have correct permissions

### `private static void permVAVetsSchedulingCaseListPositive()`

`ISTEST`

Test scenario where there is data to return and user (VA Vets) does have correct permissions

### `private static List<VCC_CaseModal> getCaseListAsUser(User userToRunAs)`

Call method being tested (getCaseList) as given userToRunAs

#### Parameters

|Param|Description|
|---|---|
|`userToRunAs`|User to test getCaseList method|

#### Returns

|Type|Description|
|---|---|
|`List<VCC_CaseModal>`|`List<VCC_CaseModal>` returned from getCaseList|

---
