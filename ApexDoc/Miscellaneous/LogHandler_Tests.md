
`ISTEST`
## Fields

### `private FIRST_STATUS` → `String`


### `private HIGH_PRIORITY` → `String`


### `private LOW_PRIORITY` → `String`


### `private MEDIUM_PRIORITY` → `String`


### `private SECOND_STATUS` → `String`


---
## Methods
### `private static void setupData()`

`TESTSETUP`
### `private static void it_should_clear_closed_status_fields_when_open()`

`ISTEST`
### `private static void it_should_set_closed_status_fields_when_closed()`

`ISTEST`
### `private static void it_should_set_owner_when_default_configured_with_user_id()`

`ISTEST`
### `private static void it_should_set_owner_when_default_configured_with_username()`

`ISTEST`
### `private static void it_should_set_owner_when_default_configured_with_queue_id()`

`ISTEST`
### `private static void it_should_set_owner_when_default_configured_with_queue_developer_name()`

`ISTEST`
### `private static void it_should_use_current_user_as_owner_when_no_default_configured()`

`ISTEST`
### `private static void it_should_keep_existing_retention_date_when_populated()`

`ISTEST`
### `private static void it_should_set_retention_date_when_configured_via_logger_settings()`

`ISTEST`
### `private static void it_should_set_retention_date_when_configured_via_scenario_rules()`

`ISTEST`
### `private static void it_should_have_null_retention_date_when_no_retention_configured()`

`ISTEST`
### `private static void it_should_set_priority_to_high_when_there_are_errors()`

`ISTEST`
### `private static void it_should_set_priority_to_medium_when_there_are_warnings()`

`ISTEST`
### `private static void it_should_grant_read_access_to_user_when_access_level_is_read()`

`ISTEST`
### `private static void it_should_grant_edit_access_to_user_when_access_level_is_edit()`

`ISTEST`
### `private static void it_should_not_grant_access_to_user_when_access_level_is_null()`

`ISTEST`
### `private static void it_should_not_grant_access_to_user_when_access_level_is_an_unknown_string()`

`ISTEST`
### `private static void it_should_run_apex_plugin_when_configured()`

`ISTEST`
---
## Classes
### LogPluginTest

**Inheritance**

[LoggerSObjectHandlerPlugin](../Plugin-Framework/LoggerSObjectHandlerPlugin.md)
 &gt; 
LogPluginTest

#### Methods
##### `public override void execute(TriggerOperation triggerOperationType, List&lt;SObject&gt; triggerNew, Map&lt;Id,SObject&gt; triggerNewMap, List&lt;SObject&gt; triggerOld, Map&lt;Id,SObject&gt; triggerOldMap)`
---

---
