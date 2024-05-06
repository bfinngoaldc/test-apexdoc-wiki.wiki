
`ISTEST`
## Fields

### `private MOCK_RELEASE_NUMBER` → `String`


### `private MOCK_RELEASE_VERSION` → `String`


---
## Methods
### `private static void it_should_return_the_logEntryEvent_sobjectType()`

`ISTEST`
### `private static void it_should_gracefully_skip_execution_when_logEntryEvents_list_is_empty()`

`ISTEST`
### `private static void it_should_not_create_log_or_log_entry_data_when_platform_event_storage_is_disabled()`

`ISTEST`
### `private static void it_should_normalize_simple_event_data_into_log_and_log_entry()`

`ISTEST`
### `private static void it_should_normalize_complex_event_data_into_log_and_log_entry()`

`ISTEST`
### `private static void it_should_normalize_event_data_for_multiple_transactions_into_multiple_logs()`

`ISTEST`
### `private static void it_should_create_tag_records_when_enabled()`

`ISTEST`
### `private static void it_should_reuse_existing_tag_records()`

`ISTEST`
### `private static void it_should_append_tags_for_contains_rule()`

`ISTEST`
### `private static void it_should_append_tags_for_equals_rule()`

`ISTEST`
### `private static void it_should_append_tags_for_regex_rule()`

`ISTEST`
### `private static void it_should_append_tags_for_startsWith_rule()`

`ISTEST`
### `private static void it_should_set_api_release_number_and_api_release_version_from_callout_when_enabled()`

`ISTEST`
### `private static void it_should_set_api_release_number_and_api_release_version_from_recent_record()`

`ISTEST`
### `private static void it_should_set_not_api_release_number_or_api_release_version_from_callout_when_disabled()`

`ISTEST`
### `private static void it_should_skip_setting_api_release_number_and_api_release_version_when_callout_fails()`

`ISTEST`
### `private static User getCurrentUser()`
### `private static Logger__c getLog()`
### `private static void validateLogFields(LogEntryEvent__e logEntryEvent, Logger__c log)`
### `private static void validateLogEntryFields(LogEntryEvent__e logEntryEvent, LogEntry__c logEntry)`
---
## Classes
### FailureCalloutMock

**Implemented types**

[HttpCalloutMock](HttpCalloutMock)

#### Methods
##### `public HttpResponse respond(HttpRequest request)`
---

### SuccessCalloutMock

**Implemented types**

[HttpCalloutMock](HttpCalloutMock)

#### Methods
##### `public HttpResponse respond(HttpRequest request)`
---

---
