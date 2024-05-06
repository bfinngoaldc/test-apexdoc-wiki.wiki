
: Test Class for TUC_CustomCasePathController


**Author** : Booz Allen

## Methods
### `public static void funcTestGetCaseDataPositive()`

`ISTEST`

- Runs the getCaseData method and tests for positive results

### `public static void unitTestNullCaseNullRepoNegative()`

`ISTEST`

- Checks the caseRepo value. CaseRepo should auto initialize if the memoized caseRepo is null.

### `public static void unitTestGetCaseDataNullIdNegative()`

`ISTEST`

- Runs the getCaseData method and tests for a negative result with a null input

### `public static void funcTestGetPicklistLabelsPositive()`

`ISTEST`

- Runs the getPickListLabels method with a sample String list from initial production, and tests for a positive return of a wrapper list

### `public static void unitTestGetPicklistLabelsEmptyListNegative()`

`ISTEST`

- Runs the getPickListLabels method with an empty list, testing for a negative result

### `public static void funcTestCaseUpdateWithMapPositive()`

`ISTEST`

- Tests the updateCaseWithJSONString function, providing a good sample data JSON, then asserts for a positive result

### `public static void unitTestCaseUpdateWithMapBadJSONNegative()`

`ISTEST`

- Tests the updateCaseWithJSONString method, providing a bad JSON entry, testing for a negative result

### `public static void unitTestCaseUpdateWithMapBadDataNegative()`

`ISTEST`

- Tests the updateCaseWithJSONString method, providing a bad JSON dataload, testing for a negative result

### `public static void unitTestCaseUpdateWithMapBadIdNegative()`

`ISTEST`

- Tests the updateCaseWithJSONString method, providing a bad id, testing for a negative result

---
