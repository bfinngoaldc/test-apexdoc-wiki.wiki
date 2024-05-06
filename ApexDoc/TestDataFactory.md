
Class Description


**Author** barne


**Version** 1.0.0

## Fields

### `public ACCOUNTS_COUNT` → `Integer`


### `public ACCOUNT_NAME_PATTERN` → `String`


### `public ACCOUNT_PATTERN` → `Map<String,Object>`


### `public ACCOUNT_STATUS_ACTIVE` → `String`


### `public CONTACTS_COUNT` → `Integer`


### `public CONTACT_NAME_PATTERN` → `String`


### `public CONTACT_PATTERN` → `Map<String,Object>`


### `public CONTRACTS_COUNT` → `Integer`


### `public CONTRACT_NAME_PATTERN` → `String`


### `public CONTRACT_PATTERN` → `Map<String,Object>`


### `public CONTRACT_STATUS_ACTIVED` → `String`


### `public CONTRACT_STATUS_DRAFT` → `String`


### `public CONTRACT_STATUS_IN_Approval_Process` → `String`


### `public DATE_END_WITHOUT_TIMESHEETS` → `String`


### `public DATE_FORMAT` → `String`


### `public DATE_START_WITHOUT_TIMESHEETS` → `String`


### `public EXPENSE_TYPE_AIRFARE` → `String`


### `public EXPENSE_TYPE_HOTEL_ROOM` → `String`


### `public EXPENSE_TYPE_MEAL` → `String`


### `public EXPENSE_TYPE_RENTAL_CAR` → `String`


### `public FILES` → `List<Map<String,String>>`


### `public PRICEBOOKS_COUNT` → `Integer`


### `public PRICEBOOK_ENTRIES_COUNT` → `Integer`


### `public PRICEBOOK_ENTRY_PATTERN` → `Map<String,Object>`


### `public PRICEBOOK_ENTRY_UNIT_PRICE` → `Decimal`


### `public PRICEBOOK_NAME_PATTERN` → `String`


### `public PRICEBOOK_PATTERN` → `Map<String,Object>`


### `public PRODUCTS_COUNT` → `Integer`


### `public PRODUCT_NAME_PATTERN` → `String`


### `public PRODUCT_PATTERN` → `Map<String,Object>`


### `public TIMESHEET_ENTRY_PATTERN` → `Map<String,Object>`


### `public TIMESHEET_STATUS_APPROVED` → `String`


### `public TIMESHEET_STATUS_NEW` → `String`


### `public TIMESHEET_STATUS_PAID` → `String`


### `public TIMESHEET_STATUS_PENDING` → `String`


### `public TIME_REPORTS_STATUS_APPROVED` → `String`


### `public TIME_REPORTS_STATUS_NEW` → `String`


### `public TIME_REPORTS_STATUS_UNLOCKED` → `String`


### `public USERS_COUNT` → `Integer`


### `public USER_NAME_PATTERN` → `String`


### `public USER_PATTERN` → `Map<String,Object>`


### `public accounts` → `List<Map<String,Object>>`


### `public configDateRanges` → `Map<String,Object>`


### `public contacts` → `List<Map<String,Object>>`


### `public contracts` → `List<Map<String,Object>>`


### `public pricebookEntries` → `List<Map<String,Object>>`


### `public pricebooks` → `List<Map<String,Object>>`


### `public products` → `List<Map<String,Object>>`


### `public timesheetEntries` → `List<Map<String,Object>>`


### `public users` → `List<Map<String,Object>>`


---
## Methods
### `public static void init()`
### `public static void insertUsers()`
### `public static List<User> getUsersFromDb()`
### `public static List<User> getStandartUsersFromDb()`
### `public static Profile getProfileFromDb(String name)`
### `public static void insertAccounts()`
### `public static List<Account> getAccountsFromDb()`
### `public static void insertContacts()`
### `public static List<Contact> getContactsFromDb()`
### `public static Set<String> getAccountsNames()`
### `public static Contact getContactFromDb()`
### `public static String getUserId()`
### `public static Set<String> getUsersIds()`
### `public static String convertDateToString(Datetime d)`
---
