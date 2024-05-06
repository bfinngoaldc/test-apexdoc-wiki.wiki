
`ISTEST`

Name: VCC_SchedulingCasesListContrUnitTests


**Author** Brenda Finn


**Date** 1/23/24


**Group** Depeche Code


**See** [VCC_SchedulingCasesListController](../Miscellaneous/VCC_SchedulingCasesListController.md)


**See** [VCC_SchedulingCasesListControllerTest for existing functional tests Suppressing PMD rule enforcing use of System.runAs() to avoid false positives caused by System.runAs() being invoked in helperMethod 'getCaseListAsUser()'. Each test method calls a private test util function called 'getCaseListAsUser(userToRunAs)' which wraps the tested method  in Test.StartTest/StopTest and System.RunAs(). This allows us to not repeat this boilerplate in every unit test,  and potentially reuse it for different personas.](VCC_SchedulingCasesListControllerTest for existing functional tests Suppressing PMD rule enforcing use of System.runAs() to avoid false positives caused by System.runAs() being invoked in helperMethod 'getCaseListAsUser()'. Each test method calls a private test util function called 'getCaseListAsUser(userToRunAs)' which wraps the tested method  in Test.StartTest/StopTest and System.RunAs(). This allows us to not repeat this boilerplate in every unit test,  and potentially reuse it for different personas.)

## Fields

### `private SYS_ADMIN_USER` → `User`


---
## Methods
### `private static void unitTestEmptySchedulingCaseListPositive()`

`ISTEST`

Test scenario where there is no data (Cases) to return

### `private static List<VCC_CaseModal> getCaseListAsUser(User userToRunAs)`

Call method being tested (getCaseList) as given userToRunAs

#### Parameters

|Param|Description|
|---|---|
|`userToRunAs`|User to test getCaseList method|

#### Returns

|Type|Description|
|---|---|
|`List<VCC_CaseModal>`| `List<VCC_CaseModal>` returned from getCaseList|

---
