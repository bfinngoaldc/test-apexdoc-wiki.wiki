
`ISTEST`
## Methods
### `private static void setUserLoggingLevel(LoggingLevel loggingLevel)`
### `private static String getMessage()`
### `private static LogMessage getLogMessage()`
### `private static SObject getRecord()`
### `private static Exception getException()`
### `private static Database getDeleteResult(Boolean isSuccess)`
### `private static List<Database.DeleteResult> getDeleteResultList()`
### `private static Database getSaveResult(Boolean isSuccess)`
### `private static List<Database.SaveResult> getSaveResultList()`
### `private static Database getUpsertResult(Boolean isSuccess, Boolean isInsert)`
### `private static List<Database.UpsertResult> getUpsertResultList()`
### `private static Database getUndeleteResult(Boolean isSuccess)`
### `private static List<Database.UndeleteResult> getUndeleteResultList()`
### `private static String getOriginLocation()`
### `private static void setup()`

`TESTSETUP`
### `private static void it_should_use_in_memory_default_settings_when_not_configured()`

`ISTEST`
### `private static void it_should_use_org_default_settings_when_configured()`

`ISTEST`
### `private static void it_should_use_profile_settings_when_configured()`

`ISTEST`
### `private static void it_should_use_user_settings_when_configured()`

`ISTEST`
### `private static void it_should_return_transaction_id()`

`ISTEST`
### `private static void it_should_generate_a_valid_uuid()`

`ISTEST`
### `private static void it_should_set_logger_version_number()`

`ISTEST`
### `private static void it_should_set_transaction_entry_number()`

`ISTEST`
### `private static void it_should_default_scenario_when_configured()`

`ISTEST`
### `private static void it_should_set_scenario()`

`ISTEST`
### `private static void it_should_set_scenario_and_apply_scenario_rule_logging_level()`

`ISTEST`
### `private static void it_should_use_last_scenario_when_multiple_scenarios_specified()`

`ISTEST`
### `private static void it_should_set_parent_transaction_id()`

`ISTEST`
### `private static void it_should_ignore_parent_transaction_id_when_set_to_current_transaction_id()`

`ISTEST`
### `private static void it_should_return_quiddity_level()`

`ISTEST`
### `private static void it_should_return_user_logging_level()`

`ISTEST`
### `private static void it_should_return_true_when_enabled()`

`ISTEST`
### `private static void it_should_return_true_when_provided_logging_level_is_enabled()`

`ISTEST`
### `private static void it_should_return_true_when_error_logging_level_is_enabled()`

`ISTEST`
### `private static void it_should_return_true_when_warn_logging_level_is_enabled()`

`ISTEST`
### `private static void it_should_return_true_when_info_logging_level_is_enabled()`

`ISTEST`
### `private static void it_should_return_true_when_debug_logging_level_is_enabled()`

`ISTEST`
### `private static void it_should_return_true_when_fine_logging_level_is_enabled()`

`ISTEST`
### `private static void it_should_return_true_when_finer_logging_level_is_enabled()`

`ISTEST`
### `private static void it_should_return_true_when_finest_logging_level_is_enabled()`

`ISTEST`
### `private static void it_should_return_true_when_saving_is_suspended()`

`ISTEST`
### `private static void it_should_suspend_saving()`

`ISTEST`
### `private static void it_should_resume_saving()`

`ISTEST`
### `private static void it_should_save_accurate_timestamp_when_logging_user_has_different_time_zone()`

`ISTEST`
### `private static void it_should_return_the_buffer_size()`

`ISTEST`
### `private static void it_should_not_save_when_saving_is_disabled()`

`ISTEST`
### `private static void it_should_save_via_event_bus_when_defaulted()`

`ISTEST`
### `private static void it_should_save_via_event_bus_when_specified_via_settings()`

`ISTEST`
### `private static void it_should_save_via_event_bus_when_specified_via_setSaveMethod()`

`ISTEST`
### `private static void it_should_save_via_queueable_when_defaulted()`

`ISTEST`
### `private static void it_should_save_via_queueable_when_specified_via_settings()`

`ISTEST`
### `private static void it_should_save_via_queueable_when_specified_via_setSaveMethod()`

`ISTEST`
### `private static void it_should_save_via_rest_api_when_defaulted()`

`ISTEST`
### `private static void it_should_save_via_rest_api_when_specified_via_settings()`

`ISTEST`
### `private static void it_should_save_via_rest_api_when_specified_via_setSaveMethod()`

`ISTEST`
### `private static void it_should_throw_exception_when_save_via_rest_api_fails()`

`ISTEST`
### `private static void it_should_save_via_synchronous_dml_when_defaulted()`

`ISTEST`
### `private static void it_should_save_via_synchronous_dml_when_specified_via_settings()`

`ISTEST`
### `private static void it_should_save_via_synchronous_dml_when_specified_via_setSaveMethod()`

`ISTEST`
### `private static void it_should_not_set_user_fields_when_anonymous_mode_enabled()`

`ISTEST`
### `private static void it_should_flush_buffer()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_logMessage_with_successful_deleteResult()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_logMessage_with_failed_deleteResult()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_logMessage_with_deleteResultList()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_logMessage_with_successful_saveResult()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_logMessage_with_failed_saveResult()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_logMessage_with_saveResultList()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_logMessage_with_successful_undeleteResult()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_logMessage_with_failed_undeleteResult()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_logMessage_with_undeleteResultList()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_logMessage_with_successful_upsertResult_when_insert()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_logMessage_with_failed_upsertResult_when_insert()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_logMessage_with_successful_upsertResult_when_update()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_logMessage_with_failed_upsertResult_when_update()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_logMessage_with_upsertResultList()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_logMessage_with_exception()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_logMessage_with_recordId_and_exception()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_logMessage_with_recordId()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_logMessage_with_record_and_exception()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_logMessage_with_record()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_logMessage_with_recordList_and_exception()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_logMessage_with_recordList()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_logMessage()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_string_message_with_successful_deleteResult()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_string_message_with_failed_deleteResult()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_string_message_with_successful_saveResult()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_string_message_with_failed_saveResult()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_string_message_with_successful_undeleteResult()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_string_message_with_failed_undeleteResult()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_string_message_with_successful_upsertResult_when_insert()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_string_message_with_failed_upsertResult_when_insert()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_string_message_with_successful_upsertResult_when_update()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_string_message_with_failed_upsertResult_when_update()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_string_message_with_deleteResultList()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_string_message_with_saveResultList()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_string_message_with_undeleteResultList()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_string_message_with_upsertResultList()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_string_message_with_exception()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_string_message_with_recordId_and_exception()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_string_message_with_recordId()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_string_message_with_record_and_exception()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_string_message_with_record()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_string_message_with_recordList_and_exception()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_string_message_with_recordList()`

`ISTEST`
### `private static void it_should_add_an_error_entry_for_string_message()`

`ISTEST`
### `private static void it_should_add_a_warn_entry_for_logMessage_with_successful_deleteResult()`

`ISTEST`
### `private static void it_should_add_a_warn_entry_for_logMessage_with_failed_deleteResult()`

`ISTEST`
### `private static void it_should_add_a_warn_entry_for_logMessage_with_successful_saveResult()`

`ISTEST`
### `private static void it_should_add_a_warn_entry_for_logMessage_with_failed_saveResult()`

`ISTEST`
### `private static void it_should_add_a_warn_entry_for_logMessage_with_successful_undeleteResult()`

`ISTEST`
### `private static void it_should_add_a_warn_entry_for_logMessage_with_failed_undeleteResult()`

`ISTEST`
### `private static void it_should_add_a_warn_entry_for_logMessage_with_successful_upsertResult_when_insert()`

`ISTEST`
### `private static void it_should_add_a_warn_entry_for_logMessage_with_failed_upsertResult_when_insert()`

`ISTEST`
### `private static void it_should_add_a_warn_entry_for_logMessage_with_successful_upsertResult_when_update()`

`ISTEST`
### `private static void it_should_add_a_warn_entry_for_logMessage_with_failed_upsertResult_when_update()`

`ISTEST`
### `private static void it_should_add_a_warn_entry_for_logMessage_with_exception()`

`ISTEST`
### `private static void it_should_add_a_warn_entry_for_logMessage_with_recordId_and_exception()`

`ISTEST`
### `private static void it_should_add_a_warn_entry_for_logMessage_with_recordId()`

`ISTEST`
### `private static void it_should_add_a_warn_entry_for_logMessage_with_record_and_exception()`

`ISTEST`
### `private static void it_should_add_a_warn_entry_for_logMessage_with_record()`

`ISTEST`
### `private static void it_should_add_a_warn_entry_for_logMessage_with_recordList_and_exception()`

`ISTEST`
### `private static void it_should_add_a_warn_entry_for_logMessage_with_recordList()`

`ISTEST`
### `private static void it_should_add_a_warn_entry_for_logMessage()`

`ISTEST`
### `private static void it_should_add_a_warn_entry_for_string_message_with_successful_deleteResult()`

`ISTEST`
### `private static void it_should_add_a_warn_entry_for_string_message_with_failed_deleteResult()`

`ISTEST`
### `private static void it_should_add_a_warn_entry_for_string_message_with_successful_saveResult()`

`ISTEST`
### `private static void it_should_add_a_warn_entry_for_string_message_with_failed_saveResult()`

`ISTEST`
### `private static void it_should_add_a_warn_entry_for_string_message_with_successful_undeleteResult()`

`ISTEST`
### `private static void it_should_add_a_warn_entry_for_string_message_with_failed_undeleteResult()`

`ISTEST`
### `private static void it_should_add_a_warn_entry_for_string_message_with_successful_upsertResult_when_insert()`

`ISTEST`
### `private static void it_should_add_a_warn_entry_for_string_message_with_failed_upsertResult_when_insert()`

`ISTEST`
### `private static void it_should_add_a_warn_entry_for_string_message_with_successful_upsertResult_when_update()`

`ISTEST`
### `private static void it_should_add_a_warn_entry_for_string_message_with_failed_upsertResult_when_update()`

`ISTEST`
### `private static void it_should_add_a_warn_entry_for_string_message_with_exception()`

`ISTEST`
### `private static void it_should_add_a_warn_entry_for_string_message_with_recordId_and_exception()`

`ISTEST`
### `private static void it_should_add_a_warn_entry_for_string_message_with_recordId()`

`ISTEST`
### `private static void it_should_add_a_warn_entry_for_string_message_with_record_and_exception()`

`ISTEST`
### `private static void it_should_add_a_warn_entry_for_string_message_with_record()`

`ISTEST`
### `private static void it_should_add_a_warn_entry_for_string_message_with_recordList_and_exception()`

`ISTEST`
### `private static void it_should_add_a_warn_entry_for_string_message_with_recordList()`

`ISTEST`
### `private static void it_should_add_a_warn_entry_for_string_message()`

`ISTEST`
### `private static void it_should_add_an_info_entry_for_logMessage_with_deleteResult()`

`ISTEST`
### `private static void it_should_add_an_info_entry_for_logMessage_with_saveResult()`

`ISTEST`
### `private static void it_should_add_an_info_entry_for_logMessage_with_undeleteResult()`

`ISTEST`
### `private static void it_should_add_an_info_entry_for_logMessage_with_upsertResult_when_insert()`

`ISTEST`
### `private static void it_should_add_an_info_entry_for_logMessage_with_upsertResult_when_update()`

`ISTEST`
### `private static void it_should_add_an_info_entry_for_logMessage_with_deleteResultList()`

`ISTEST`
### `private static void it_should_add_an_info_entry_for_logMessage_with_saveResultList()`

`ISTEST`
### `private static void it_should_add_an_info_entry_for_logMessage_with_undeleteResultList()`

`ISTEST`
### `private static void it_should_add_an_info_entry_for_logMessage_with_upsertResultList()`

`ISTEST`
### `private static void it_should_add_an_info_entry_for_logMessage_with_recordId()`

`ISTEST`
### `private static void it_should_add_an_info_entry_for_logMessage_with_record()`

`ISTEST`
### `private static void it_should_add_an_info_entry_for_logMessage_with_recordList()`

`ISTEST`
### `private static void it_should_add_an_info_entry_for_logMessage()`

`ISTEST`
### `private static void it_should_add_an_info_entry_for_string_message_with_deleteResult()`

`ISTEST`
### `private static void it_should_add_an_info_entry_for_string_message_with_saveResult()`

`ISTEST`
### `private static void it_should_add_an_info_entry_for_string_message_with_undeleteResult()`

`ISTEST`
### `private static void it_should_add_an_info_entry_for_string_message_with_upsertResult_when_insert()`

`ISTEST`
### `private static void it_should_add_an_info_entry_for_string_message_with_upsertResult_when_update()`

`ISTEST`
### `private static void it_should_add_an_info_entry_for_string_message_with_deleteResultList()`

`ISTEST`
### `private static void it_should_add_an_info_entry_for_string_message_with_saveResultList()`

`ISTEST`
### `private static void it_should_add_an_info_entry_for_string_message_with_undeleteResultList()`

`ISTEST`
### `private static void it_should_add_an_info_entry_for_string_message_with_upsertResultList()`

`ISTEST`
### `private static void it_should_add_an_info_entry_for_string_message_with_recordId()`

`ISTEST`
### `private static void it_should_add_an_info_entry_for_string_message_with_record()`

`ISTEST`
### `private static void it_should_add_an_info_entry_for_string_message_with_recordList()`

`ISTEST`
### `private static void it_should_add_an_info_entry_for_string_message()`

`ISTEST`
### `private static void it_should_add_an_debug_entry_for_logMessage_with_deleteResult()`

`ISTEST`
### `private static void it_should_add_an_debug_entry_for_logMessage_with_saveResult()`

`ISTEST`
### `private static void it_should_add_an_debug_entry_for_logMessage_with_undeleteResult()`

`ISTEST`
### `private static void it_should_add_an_debug_entry_for_logMessage_with_upsertResult_when_insert()`

`ISTEST`
### `private static void it_should_add_an_debug_entry_for_logMessage_with_upsertResult_when_update()`

`ISTEST`
### `private static void it_should_add_an_debug_entry_for_logMessage_with_deleteResultList()`

`ISTEST`
### `private static void it_should_add_an_debug_entry_for_logMessage_with_saveResultList()`

`ISTEST`
### `private static void it_should_add_an_debug_entry_for_logMessage_with_undeleteResultList()`

`ISTEST`
### `private static void it_should_add_an_debug_entry_for_logMessage_with_upsertResultList()`

`ISTEST`
### `private static void it_should_add_an_debug_entry_for_logMessage_with_recordId()`

`ISTEST`
### `private static void it_should_add_an_debug_entry_for_logMessage_with_record()`

`ISTEST`
### `private static void it_should_add_an_debug_entry_for_logMessage_with_recordList()`

`ISTEST`
### `private static void it_should_add_an_debug_entry_for_logMessage()`

`ISTEST`
### `private static void it_should_add_an_debug_entry_for_string_message_with_deleteResult()`

`ISTEST`
### `private static void it_should_add_an_debug_entry_for_string_message_with_saveResult()`

`ISTEST`
### `private static void it_should_add_an_debug_entry_for_string_message_with_undeleteResult()`

`ISTEST`
### `private static void it_should_add_an_debug_entry_for_string_message_with_upsertResult_when_insert()`

`ISTEST`
### `private static void it_should_add_an_debug_entry_for_string_message_with_upsertResult_when_update()`

`ISTEST`
### `private static void it_should_add_an_debug_entry_for_string_message_with_deleteResultList()`

`ISTEST`
### `private static void it_should_add_an_debug_entry_for_string_message_with_saveResultList()`

`ISTEST`
### `private static void it_should_add_an_debug_entry_for_string_message_with_undeleteResultList()`

`ISTEST`
### `private static void it_should_add_an_debug_entry_for_string_message_with_upsertResultList()`

`ISTEST`
### `private static void it_should_add_an_debug_entry_for_string_message_with_recordId()`

`ISTEST`
### `private static void it_should_add_an_debug_entry_for_string_message_with_record()`

`ISTEST`
### `private static void it_should_add_an_debug_entry_for_string_message_with_recordList()`

`ISTEST`
### `private static void it_should_add_an_debug_entry_for_string_message()`

`ISTEST`
### `private static void it_should_add_an_fine_entry_for_logMessage_with_deleteResult()`

`ISTEST`
### `private static void it_should_add_an_fine_entry_for_logMessage_with_saveResult()`

`ISTEST`
### `private static void it_should_add_an_fine_entry_for_logMessage_with_undeleteResult()`

`ISTEST`
### `private static void it_should_add_an_fine_entry_for_logMessage_with_upsertResult_when_insert()`

`ISTEST`
### `private static void it_should_add_an_fine_entry_for_logMessage_with_upsertResult_when_update()`

`ISTEST`
### `private static void it_should_add_an_fine_entry_for_logMessage_with_deleteResultList()`

`ISTEST`
### `private static void it_should_add_an_fine_entry_for_logMessage_with_saveResultList()`

`ISTEST`
### `private static void it_should_add_an_fine_entry_for_logMessage_with_undeleteResultList()`

`ISTEST`
### `private static void it_should_add_an_fine_entry_for_logMessage_with_upsertResultList()`

`ISTEST`
### `private static void it_should_add_an_fine_entry_for_logMessage_with_recordId()`

`ISTEST`
### `private static void it_should_add_an_fine_entry_for_logMessage_with_record()`

`ISTEST`
### `private static void it_should_add_an_fine_entry_for_logMessage_with_recordList()`

`ISTEST`
### `private static void it_should_add_an_fine_entry_for_logMessage()`

`ISTEST`
### `private static void it_should_add_an_fine_entry_for_string_message_with_deleteResult()`

`ISTEST`
### `private static void it_should_add_an_fine_entry_for_string_message_with_saveResult()`

`ISTEST`
### `private static void it_should_add_an_fine_entry_for_string_message_with_undeleteResult()`

`ISTEST`
### `private static void it_should_add_an_fine_entry_for_string_message_with_upsertResult_when_insert()`

`ISTEST`
### `private static void it_should_add_an_fine_entry_for_string_message_with_upsertResult_when_update()`

`ISTEST`
### `private static void it_should_add_an_fine_entry_for_string_message_with_deleteResultList()`

`ISTEST`
### `private static void it_should_add_an_fine_entry_for_string_message_with_saveResultList()`

`ISTEST`
### `private static void it_should_add_an_fine_entry_for_string_message_with_undeleteResultList()`

`ISTEST`
### `private static void it_should_add_an_fine_entry_for_string_message_with_upsertResultList()`

`ISTEST`
### `private static void it_should_add_an_fine_entry_for_string_message_with_recordId()`

`ISTEST`
### `private static void it_should_add_an_fine_entry_for_string_message_with_record()`

`ISTEST`
### `private static void it_should_add_an_fine_entry_for_string_message_with_recordList()`

`ISTEST`
### `private static void it_should_add_an_fine_entry_for_string_message()`

`ISTEST`
### `private static void it_should_add_an_finer_entry_for_logMessage_with_deleteResult()`

`ISTEST`
### `private static void it_should_add_an_finer_entry_for_logMessage_with_saveResult()`

`ISTEST`
### `private static void it_should_add_an_finer_entry_for_logMessage_with_undeleteResult()`

`ISTEST`
### `private static void it_should_add_an_finer_entry_for_logMessage_with_upsertResult_when_insert()`

`ISTEST`
### `private static void it_should_add_an_finer_entry_for_logMessage_with_upsertResult_when_update()`

`ISTEST`
### `private static void it_should_add_an_finer_entry_for_logMessage_with_deleteResultList()`

`ISTEST`
### `private static void it_should_add_an_finer_entry_for_logMessage_with_saveResultList()`

`ISTEST`
### `private static void it_should_add_an_finer_entry_for_logMessage_with_undeleteResultList()`

`ISTEST`
### `private static void it_should_add_an_finer_entry_for_logMessage_with_upsertResultList()`

`ISTEST`
### `private static void it_should_add_an_finer_entry_for_logMessage_with_recordId()`

`ISTEST`
### `private static void it_should_add_an_finer_entry_for_logMessage_with_record()`

`ISTEST`
### `private static void it_should_add_an_finer_entry_for_logMessage_with_recordList()`

`ISTEST`
### `private static void it_should_add_an_finer_entry_for_logMessage()`

`ISTEST`
### `private static void it_should_add_an_finer_entry_for_string_message_with_deleteResult()`

`ISTEST`
### `private static void it_should_add_an_finer_entry_for_string_message_with_saveResult()`

`ISTEST`
### `private static void it_should_add_an_finer_entry_for_string_message_with_undeleteResult()`

`ISTEST`
### `private static void it_should_add_an_finer_entry_for_string_message_with_upsertResult_when_insert()`

`ISTEST`
### `private static void it_should_add_an_finer_entry_for_string_message_with_upsertResult_when_update()`

`ISTEST`
### `private static void it_should_add_an_finer_entry_for_string_message_with_deleteResultList()`

`ISTEST`
### `private static void it_should_add_an_finer_entry_for_string_message_with_saveResultList()`

`ISTEST`
### `private static void it_should_add_an_finer_entry_for_string_message_with_undeleteResultList()`

`ISTEST`
### `private static void it_should_add_an_finer_entry_for_string_message_with_upsertResultList()`

`ISTEST`
### `private static void it_should_add_an_finer_entry_for_string_message_with_recordId()`

`ISTEST`
### `private static void it_should_add_an_finer_entry_for_string_message_with_record()`

`ISTEST`
### `private static void it_should_add_an_finer_entry_for_string_message_with_recordList()`

`ISTEST`
### `private static void it_should_add_an_finer_entry_for_string_message()`

`ISTEST`
### `private static void it_should_add_an_finest_entry_for_logMessage_with_deleteResult()`

`ISTEST`
### `private static void it_should_add_an_finest_entry_for_logMessage_with_saveResult()`

`ISTEST`
### `private static void it_should_add_an_finest_entry_for_logMessage_with_undeleteResult()`

`ISTEST`
### `private static void it_should_add_an_finest_entry_for_logMessage_with_upsertResult_when_insert()`

`ISTEST`
### `private static void it_should_add_an_finest_entry_for_logMessage_with_upsertResult_when_update()`

`ISTEST`
### `private static void it_should_add_an_finest_entry_for_logMessage_with_deleteResultList()`

`ISTEST`
### `private static void it_should_add_an_finest_entry_for_logMessage_with_saveResultList()`

`ISTEST`
### `private static void it_should_add_an_finest_entry_for_logMessage_with_undeleteResultList()`

`ISTEST`
### `private static void it_should_add_an_finest_entry_for_logMessage_with_upsertResultList()`

`ISTEST`
### `private static void it_should_add_an_finest_entry_for_logMessage_with_recordId()`

`ISTEST`
### `private static void it_should_add_an_finest_entry_for_logMessage_with_record()`

`ISTEST`
### `private static void it_should_add_an_finest_entry_for_logMessage_with_recordList()`

`ISTEST`
### `private static void it_should_add_an_finest_entry_for_logMessage()`

`ISTEST`
### `private static void it_should_add_an_finest_entry_for_string_message_with_deleteResult()`

`ISTEST`
### `private static void it_should_add_an_finest_entry_for_string_message_with_saveResult()`

`ISTEST`
### `private static void it_should_add_an_finest_entry_for_string_message_with_undeleteResult()`

`ISTEST`
### `private static void it_should_add_an_finest_entry_for_string_message_with_upsertResult_when_insert()`

`ISTEST`
### `private static void it_should_add_an_finest_entry_for_string_message_with_upsertResult_when_update()`

`ISTEST`
### `private static void it_should_add_an_finest_entry_for_string_message_with_deleteResultList()`

`ISTEST`
### `private static void it_should_add_an_finest_entry_for_string_message_with_saveResultList()`

`ISTEST`
### `private static void it_should_add_an_finest_entry_for_string_message_with_undeleteResultList()`

`ISTEST`
### `private static void it_should_add_an_finest_entry_for_string_message_with_upsertResultList()`

`ISTEST`
### `private static void it_should_add_an_finest_entry_for_string_message_with_recordId()`

`ISTEST`
### `private static void it_should_add_an_finest_entry_for_string_message_with_record()`

`ISTEST`
### `private static void it_should_add_an_finest_entry_for_string_message_with_recordList()`

`ISTEST`
### `private static void it_should_add_an_finest_entry_for_string_message()`

`ISTEST`
### `private static void it_should_add_a_new_entry_for_loggingLevel_with_logMessage_and_shouldSave_override()`

`ISTEST`
### `private static void it_should_not_add_a_new_entry_for_loggingLevel_with_logMessage_and_shouldNotSave_override()`

`ISTEST`
### `private static void it_should_add_a_new_entry_for_loggingLevel_with_logMessage()`

`ISTEST`
### `private static void it_should_add_a_new_entry_for_loggingLevel_with_string_and_shouldSave_override()`

`ISTEST`
### `private static void it_should_not_add_a_new_entry_for_loggingLevel_with_string_and_shouldNotSave_override()`

`ISTEST`
### `private static void it_should_add_a_new_entry_for_loggingLevel_with_string()`

`ISTEST`
### `private static void it_should_return_logging_levels_for_string_names()`

`ISTEST`
### `private static void it_should_return_log_when_id_provided()`

`ISTEST`
### `private static void it_should_return_log_when_transaction_id_provided()`

`ISTEST`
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
